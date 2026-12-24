---
start_date: 2026-12-24
mlflow_issue: https://github.com/mlflow/mlflow/issues/24491
rfc_pr:
---

<!-- markdownlint-disable-file MD041 -->

| Author(s)              | [aishdbx](https://github.com/aishdbx) |
| :--------------------- | :------------------------------------ |
| **Date Last Modified** | 2026-12-24                            |

<!-- markdownlint-disable MD025 -->

> **Code references.** File paths and symbol names below were checked against MLflow `3.19.1.dev0`
> (`mlflow/mlflow` master at `d7fa59091`). Symbol names are the stable reference; no line numbers are given.

# Summary: Rule-Based Routing for the AI Gateway

Today a gateway endpoint sends every request to the same set of PRIMARY models. It either uses the first one or
splits traffic by weight (`REQUEST_BASED_TRAFFIC_SPLIT`), with an optional sequential FALLBACK chain. Nothing about
the request itself changes where it goes.

This RFC adds a `RULE_BASED` routing strategy. An endpoint's PRIMARY models are put into named **routing groups**
(for example `budget` and `frontier`). An ordered list of **routing rules** looks at attributes the gateway reads from
the request body (estimated prompt size, message count, whether tools or images are present, keywords in the latest
user message, and so on) and picks a group. The first rule that matches wins. If none match, the request goes to a
default group. Inside the chosen group, the existing weighted traffic split applies, and the endpoint's FALLBACK chain
applies after it, so neither feature changes.

The rules are evaluated server-side from the payload. Clients keep calling one endpoint name and do not need to know
the routing criteria. That was the main point raised in the issue discussion.

This is Phase 1 of the plan agreed in [#24491](https://github.com/mlflow/mlflow/issues/24491). It is stateless and
deterministic. Adaptive selection (Phase 2) and session stickiness (Phase 3) are sketched at the end. They are not part
of this proposal, but the design leaves room for them.

# Basic example

An endpoint that sends short, tool-free requests to a cheap model and longer or harder requests to a frontier model,
with cross-provider fallback:

```yaml
# Body of CreateGatewayEndpoint / UpdateGatewayEndpoint (JSON shown as YAML for readability)
name: support-assistant
routing_strategy: RULE_BASED
model_configs:
  - model_definition_id: d-gpt-mini       # budget
    linkage_type: PRIMARY
    routing_group: budget
  - model_definition_id: d-claude-haiku   # budget, 30% of budget traffic
    linkage_type: PRIMARY
    routing_group: budget
    weight: 0.3
  - model_definition_id: d-claude-opus    # frontier
    linkage_type: PRIMARY
    routing_group: frontier
  - model_definition_id: d-gpt-frontier   # fallback for any group
    linkage_type: FALLBACK
    fallback_order: 0
routing_config:
  default_group: budget
  rules:
    - name: long-context
      conditions:
        - attribute: ESTIMATED_INPUT_TOKENS
          operator: GT
          number_value: 8000
      route_to: frontier
    - name: agentic
      conditions:
        - attribute: HAS_TOOLS
          operator: EQ
          bool_value: true
        - attribute: MESSAGE_COUNT
          operator: GTE
          number_value: 6
      route_to: frontier
    - name: hard-keywords
      conditions:
        - attribute: LAST_USER_MESSAGE
          operator: CONTAINS_ANY
          string_values: ["prove", "step by step", "refactor", "root cause"]
      route_to: frontier
fallback_config:
  strategy: SEQUENTIAL
```

The client does not change. It still calls the endpoint by name:

```python
from openai import OpenAI

client = OpenAI(base_url="http://localhost:5000/gateway/openai/v1", api_key="unused")
client.chat.completions.create(
    model="support-assistant",
    messages=[{"role": "user", "content": "What are your opening hours?"}],
)  # -> budget group (no rule matched)
```

## Motivation

Many teams now use several models with very different prices. A frontier model can cost one or two orders of
magnitude more per token than a small model, while most production traffic (FAQs, short rewrites, classification)
does not need it. A common pattern is "use the small model unless the request looks hard". Today an MLflow user who
wants that has two options:

1. Create one gateway endpoint per tier and make every client choose. The criteria then end up copied across every
   application, and changing them means redeploying clients.
2. Put a separate routing service in front of the gateway. That service then has to re-implement the gateway's
   payload formats (OpenAI chat, Responses, Anthropic Messages, Gemini), and the gateway's traces, budgets and
   guardrails no longer cover the routing decision.

The gateway already has what this needs. It parses every supported payload format, owns the endpoint-to-model
mapping, and has a provider layer that is already composable (`TrafficRouteProvider`, `FallbackProvider`). The missing
part is a provider that picks a group of models based on the request.

### Goals

- Route a request to one of several model groups based on attributes the server reads from the request.
- Keep clients unaware of the routing criteria: one endpoint name, no extra headers needed.
- Reuse the existing traffic split (within a group) and fallback chain (after the group), unchanged.
- Be predictable: the same request always maps to the same group, and the decision shows up in the trace.
- Work across all gateway entry points that route through `_create_provider`: `/gateway/{endpoint}/mlflow/invocations`,
  `/gateway/mlflow/v1/chat/completions` and the OpenAI, Anthropic and Gemini passthrough routes.

### Out of scope

- **Learned or LLM-based classification** (OpenRouter Auto, LiteLLM's LLM classifier). This RFC only covers cheap,
  deterministic signals. A classifier could be added later as a new attribute (see Open questions).
- **Runtime signals** such as provider latency, error rate, or availability. These are Phase 2.
- **Session stickiness.** This is Phase 3.
- **The legacy YAML gateway** (`mlflow/gateway/app.py`, `mlflow/gateway/config.py`). It is in maintenance mode, and
  this RFC only changes the database-backed gateway in the tracking server.
- **Arbitrary JSON-path matching on the request body.** See Alternatives.

## How other gateways do this

The maintainers asked how similar products handle this. Here is a short survey, based on each product's public docs as
of December 2026:

| Product                          | How the target is chosen                                                                                                                                                                                                                                                                                    | Deterministic? | Who supplies the signal                              |
| :------------------------------- | :---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | :------------- | :--------------------------------------------------- |
| **OpenRouter Auto Router**       | A fast model rates the request on several aspects (task type, difficulty, vision). A policy then weighs that rating against live prices, cache status and benchmarks, within a `cost_tier`. The user can only restrict the pool (`allowed_models`, `excluded_models`).                                         | No             | Server (learned)                                     |
| **LiteLLM complexity router**    | Keyword rules (`keyword_tier_rules`) are checked first. Then a classifier assigns `SIMPLE` / `MEDIUM` / `COMPLEX` / `REASONING`. The default classifier is a heuristic scorer using token count, code presence, reasoning markers and similar signals. An LLM classifier or a custom plugin can replace it. A tier maps to one model or a list. | Default: yes   | Server (heuristics)                                  |
| **Portkey conditional routing**  | An ordered list of `conditions`, each a Mongo-style `query` (`$eq`, `$gt`, `$in`, `$regex`, `$and`, `$or`) over `metadata.*`, `params.*` and `url.pathname`. The first match picks a named target, otherwise `default`.                                                                                       | Yes            | Mostly the client (metadata) plus primitive params   |

What I take from this:

- **Keyword matching and size heuristics are the common baseline.** LiteLLM checks keyword rules before its
  classifier, and its default classifier uses no model. This RFC gives operators those signals as explicit attributes.
  It does not ship a fixed scorer.
- **Portkey's rule shape fits the MLflow gateway well.** Its rules are an ordered list, the first match wins, and there
  is a mandatory default. But Portkey's conditions mostly read client-supplied `metadata`, and `params.*` only covers
  primitive values. So Portkey cannot route on prompt length or on whether tools are present without the client's
  help. This RFC keeps the rule shape and replaces client metadata with attributes the server computes.
- **Tier → list of models** (LiteLLM) maps directly onto the existing PRIMARY-with-weights model, so a group is just
  that.

## Config shape: full examples of both options

The issue discussion asked for complete configurations of both candidate shapes. Both examples below describe the same
endpoint:

- Short, tool-free requests go to a budget tier, which splits traffic 70/30 between two cheap models.
- Requests that are long, agentic (tools and a long conversation), or that ask for hard work ("prove", "root cause",
  ...) go to a frontier model.
- Any failure falls back to a second frontier provider.

Only the routing part differs. Models, groups and fallback are the same in both.

**Option A: operator DSL.** Conditions are a nested expression tree with `all` / `any` / `not` and Mongo-style
comparators (similar to Portkey):

```yaml
name: support-assistant
routing_strategy: RULE_BASED
model_configs:
  - {model_definition_id: d-gpt-mini,     linkage_type: PRIMARY,  routing_group: budget, weight: 0.7}
  - {model_definition_id: d-claude-haiku, linkage_type: PRIMARY,  routing_group: budget, weight: 0.3}
  - {model_definition_id: d-claude-opus,  linkage_type: PRIMARY,  routing_group: frontier}
  - {model_definition_id: d-gpt-frontier, linkage_type: FALLBACK, fallback_order: 0}
fallback_config:
  strategy: SEQUENTIAL
routing_config:
  default_group: budget
  rules:
    - name: needs-frontier
      route_to: frontier
      when:
        any:
          - estimated_input_tokens: {gt: 8000}
          - all:
              - has_tools: {eq: true}
              - message_count: {gte: 6}
          - last_user_message: {contains_any: ["prove", "step by step", "refactor", "root cause"]}
```

**Option B: simpler declarative form (proposed).** Each rule is a flat list of conditions that must all hold, built
from a fixed set of attributes and comparators. OR is written as separate rules that route to the same group:

```yaml
name: support-assistant
routing_strategy: RULE_BASED
model_configs:
  - {model_definition_id: d-gpt-mini,     linkage_type: PRIMARY,  routing_group: budget, weight: 0.7}
  - {model_definition_id: d-claude-haiku, linkage_type: PRIMARY,  routing_group: budget, weight: 0.3}
  - {model_definition_id: d-claude-opus,  linkage_type: PRIMARY,  routing_group: frontier}
  - {model_definition_id: d-gpt-frontier, linkage_type: FALLBACK, fallback_order: 0}
fallback_config:
  strategy: SEQUENTIAL
routing_config:
  default_group: budget
  rules:
    - name: long-context
      route_to: frontier
      conditions:
        - {attribute: ESTIMATED_INPUT_TOKENS, operator: GT, number_value: 8000}
    - name: agentic
      route_to: frontier
      conditions:
        - {attribute: HAS_TOOLS,     operator: EQ,  bool_value: true}
        - {attribute: MESSAGE_COUNT, operator: GTE, number_value: 6}
    - name: hard-keywords
      route_to: frontier
      conditions:
        - attribute: LAST_USER_MESSAGE
          operator: CONTAINS_ANY
          string_values: ["prove", "step by step", "refactor", "root cause"]
```

Option B is a little longer, but I prefer it for v1:

- **It maps directly onto proto messages and form fields.** Option A's recursive `any`/`all` tree needs a recursive proto
  message or a JSON blob, and a tree editor in the UI.
- **Every rule has a name.** That name is what the trace records, so "why did this go to frontier?" has a one-word
  answer: `hard-keywords` rather than "the third branch of `needs-frontier`".
- **Validation is per condition.** Each condition can be checked when the endpoint is saved, and an error message can
  point at a single rule and condition.
- **Option A can still be added later.** A `when` tree can be introduced as an alternative to `conditions` on the same
  rule without breaking anything. Going the other way, from A to B, would be a breaking change.

## Detailed design

### Concepts

- **Routing group.** A label on a PRIMARY model mapping. All PRIMARY mappings with the same label form a group, and
  inside a group the existing `weight` field splits traffic exactly as `REQUEST_BASED_TRAFFIC_SPLIT` does today. A
  group with one model just uses that model.
- **Routing rule.** It has an optional name, a list of conditions that must all hold (AND), and a `route_to` group.
- **Routing config.** An ordered list of rules plus a required `default_group`. Rules are checked in order and the
  first full match wins. If no rule matches, the request goes to `default_group`.

There is no OR inside a rule. To express OR, write two rules that route to the same group. This keeps each rule
readable on one line in the UI and avoids nested expression trees in the proto and the database.

### Request attributes

Each attribute is computed once per request from the payload, after pre-LLM guardrails have run. That way a
sanitization guardrail that rewrites the prompt is seen by the router. The table defines every attribute in v1:

| Attribute                | Type    | Definition                                                                                                                                                                   |
| :----------------------- | :------ | :--------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `ESTIMATED_INPUT_TOKENS` | number  | `ceil(text_chars / 4)` over all text in `messages` / `input` / `system` (and `tools` definitions). This is an approximation that doesn't depend on the provider. See Drawbacks. |
| `MESSAGE_COUNT`          | number  | Number of entries in `messages` (or `input` items for Responses, `contents` for Gemini). The system prompt is not counted.                                                    |
| `MAX_OUTPUT_TOKENS`      | number  | `max_tokens` / `max_completion_tokens` / `max_output_tokens` / `generationConfig.maxOutputTokens`, whichever the format uses. Missing if the client didn't set one.          |
| `HAS_TOOLS`              | boolean | The request declares at least one tool or function.                                                                                                                          |
| `HAS_IMAGES`             | boolean | Any message has an image (or other non-text) content part.                                                                                                                  |
| `RESPONSE_FORMAT`        | string  | `text`, `json_object` or `json_schema`. Missing if unset.                                                                                                                    |
| `STREAM`                 | boolean | The request asks for streaming.                                                                                                                                              |
| `LAST_USER_MESSAGE`      | string  | Text of the most recent user-role message that has text, with multiple text parts joined by `\n`. Only usable with `CONTAINS_ANY`. User turns that carry only tool results are skipped, so an agent loop keeps matching on the user's question. |

The extraction code is the only format-specific part, and it lives in one module
(`mlflow/gateway/rule_based_routing.py`). It reads the shared shapes of each supported format (`messages`, `contents`,
`input`, `system` / `instructions` / `systemInstruction`, content parts with `text` or an image type) instead of
branching per route. Two inputs come from the route rather than the body: embeddings requests only produce
`ESTIMATED_INPUT_TOKENS`, and Gemini `streamGenerateContent` sets `STREAM`. The raw proxy route
(`/gateway/{endpoint}/proxy/...`) has an opaque body, so it produces no attributes and always uses `default_group`.

**Missing attributes.** If a condition references an attribute the request does not have, the condition is false (the
same rule as Portkey). It is never an error. A rule like "`MAX_OUTPUT_TOKENS` > 4000" therefore does not match
requests that leave `max_tokens` unset.

### Operators

| Operator              | Valid for        | Value field     |
| :-------------------- | :--------------- | :-------------- |
| `EQ`, `NE`            | number, boolean, string | matching `*_value` |
| `GT`, `GTE`, `LT`, `LTE` | number        | `number_value`  |
| `IN`, `NOT_IN`        | string           | `string_values` |
| `CONTAINS_ANY`        | `LAST_USER_MESSAGE` | `string_values` |

`CONTAINS_ANY` is a case-insensitive substring match. There is no regex in v1 because a user-supplied regex run on
every request is a ReDoS risk and needs a timeout story. Substring matching covers the keyword use case that LiteLLM
and the issue thread describe.

### API and proto changes

All changes are additive and optional. They go in `mlflow/protos/service.proto`:

```protobuf
enum RoutingStrategy {
  ROUTING_STRATEGY_UNSPECIFIED = 0;
  REQUEST_BASED_TRAFFIC_SPLIT = 1;
  // Pick a routing group per request from routing_config rules
  RULE_BASED = 2;
}

message GatewayEndpointModelConfig {
  // ... existing fields 1-4 ...
  // Routing group for PRIMARY models when routing_strategy is RULE_BASED
  optional string routing_group = 5;
}
// GatewayEndpointModelMapping gets the same field.

enum RoutingAttribute {
  ROUTING_ATTRIBUTE_UNSPECIFIED = 0;
  ESTIMATED_INPUT_TOKENS = 1;
  MESSAGE_COUNT = 2;
  MAX_OUTPUT_TOKENS = 3;
  HAS_TOOLS = 4;
  HAS_IMAGES = 5;
  RESPONSE_FORMAT = 6;
  STREAM = 7;
  LAST_USER_MESSAGE = 8;
}

enum RoutingOperator {
  ROUTING_OPERATOR_UNSPECIFIED = 0;
  EQ = 1; NE = 2; GT = 3; GTE = 4; LT = 5; LTE = 6;
  IN = 7; NOT_IN = 8; CONTAINS_ANY = 9;
}

message RoutingCondition {
  optional RoutingAttribute attribute = 1;
  optional RoutingOperator operator = 2;
  optional double number_value = 3;
  optional bool bool_value = 4;
  optional string string_value = 5;
  repeated string string_values = 6;
}

message RoutingRule {
  optional string name = 1;
  repeated RoutingCondition conditions = 2;  // AND
  optional string route_to = 3;              // routing group name
}

message RoutingConfig {
  repeated RoutingRule rules = 1;            // first match wins
  optional string default_group = 2;
}

// New optional field on GatewayEndpoint, CreateGatewayEndpoint and UpdateGatewayEndpoint:
//   optional RoutingConfig routing_config = <next free tag>;
```

The value fields are typed instead of a single string so that validation can reject a type mismatch (for example
`GT` with a `string_value`) when the endpoint is written, rather than when a request arrives.

The Python entities in `mlflow/entities/gateway_endpoint.py` mirror these (`RoutingConfig`, `RoutingRule`,
`RoutingCondition`), plus a `routing_group` field on `GatewayEndpointModelConfig` and `GatewayEndpointModelMapping`.
`MlflowClient.create_gateway_endpoint` / `update_gateway_endpoint` and the REST store gain a `routing_config` argument.

### Validation (on create and update)

Validation runs in the SQLAlchemy gateway mixin, next to `_validate_endpoint_model_weights`, and raises
`INVALID_PARAMETER_VALUE` when:

- `routing_strategy` is `RULE_BASED` and `routing_config` is missing, or `routing_config` is set with any other strategy.
- Any PRIMARY mapping has no `routing_group` under `RULE_BASED`, or any mapping has a `routing_group` under another
  strategy. FALLBACK mappings may never have a group because the fallback chain is shared by every group.
- `default_group` or any `route_to` names a group that has no PRIMARY models.
- A rule has no conditions. A catch-all rule is what `default_group` is for.
- Two rules have the same name, or a rule is named `default`. That name is reserved for the trace attribute recorded
  when no rule matches.
- An operator is not valid for the attribute's type, or the value field does not match the operator.
- Group weights fail `_validate_gateway_traffic_weights`, which is applied per group.
- There are more than 50 rules or 100 `string_values` in one condition. These limits keep evaluation cheap and are
  easy to raise later.

A group that no rule routes to is allowed but logged at `WARNING`. It is usually a mistake, but it is useful while
staging a config.

The same checks run on the endpoint's resulting state for `UpdateGatewayEndpoint`, attaching a model, and detaching a
model. So detaching the last model of a group that a rule targets is rejected. Switching `routing_strategy` away from
`RULE_BASED` clears `routing_config`, and clears the groups on existing models unless new `model_configs` are passed
in the same call. This saves the caller from undoing each rule-based setting by hand.

### Storage

The schema change has one Alembic migration:

- `endpoints.routing_config_json` (`Text`, nullable). It stores the `RoutingConfig` as JSON, the same way
  `fallback_config_json` is stored today.
- `endpoint_model_mappings.routing_group` (`String(64)`, nullable).

Existing rows get `NULL` and keep their current behavior. `GatewayEndpointConfig` (the resolved runtime config in
`mlflow/store/tracking/gateway/entities.py`) gains `routing_config`, and `GatewayModelConfig` gains `routing_group`.
Both are carried through `to_dict` / `from_dict` so the cached config works unchanged.

### Request path

`_create_provider` in `mlflow/server/gateway_api.py` gains a third branch:

```text
RULE_BASED:
  for each group:
      group_provider = single provider            if 1 model
                     = TrafficRouteProvider(...)  if >1 model (weights within group)
  primary_provider = RuleBasedRouteProvider(groups, routing_config)

(then, unchanged) wrap primary_provider in FallbackProvider if fallback_config is set
```

`RuleBasedRouteProvider` is a new `BaseProvider` next to `TrafficRouteProvider` in `mlflow/gateway/providers/base.py`.
Each method (`chat`, `chat_stream`, `embeddings`, `passthrough`, `proxy`, ...) extracts attributes from its payload,
evaluates the rules, and delegates to the chosen group's provider. Because it sits inside `FallbackProvider`, a failure
in the chosen group falls through to the endpoint's FALLBACK models just as a failure of the single PRIMARY model does
today.

At request time, models whose API key was deleted are already dropped from the resolved config. If that empties a
group, rules that route to it are skipped and the request is checked against the next rule. If it empties the default
group, the endpoint returns an error, as an endpoint with no usable PRIMARY model does today. Fallback does not try other groups. That would quietly send "hard" requests to the budget model, which is the
opposite of what the operator configured.

The router runs inside the provider call, so it sees the payload after `run_pre_llm_guardrails`. Budget checks and
guardrails stay per endpoint. They do not depend on the group.

**Cost.** Attribute extraction is a single pass over the message list, with string lengths and one lower-cased copy of
the last user message for keyword checks. Rule evaluation is at most 50 rules with a few comparisons each. This is
negligible next to an upstream LLM call.

### Observability

When usage tracking is on, the gateway span gets two attributes, defined next to the gateway's other span attributes
in `GatewaySpanAttributeKey`: `routing_group` (the chosen group) and `routing_rule` (the matching rule's name, its
index as `rule-<n>` if it is unnamed, or `default`). This lets users answer "what share of traffic went to frontier,
and why" with existing trace search, without new infrastructure. Neither value is request content, so both are kept
when `exclude_content` is on.

### UI

The endpoint editor gets a "Rule-based" option next to the existing traffic-split and fallback controls. Each PRIMARY
model row gets a group field. A rules table has one row per rule (attribute, operator, value, route to) and a default
group selector. The UI will ship as a separate PR after the backend.

### Rollout as PRs

1. **Backend** (proto, entities, store, migration, `RuleBasedRouteProvider`, attribute extraction, tests). This PR is
   open as a draft alongside the RFC so reviewers can see the design in code.
2. **UI** for creating and editing rule-based endpoints.
3. **Docs**: a new section in the AI Gateway routing docs with the examples above.

## Drawbacks

- **The token estimate is rough.** `chars / 4` is close for English with OpenAI- and Anthropic-style tokenizers, but
  it undercounts code-heavy and CJK text. For "route to the big model above ~8k tokens", a 20% error is acceptable.
  For anything that has to be exact (context-window limits), it is not, and the docs will say so. A real tokenizer
  would add a dependency and a per-provider choice, so it is not worth it for routing.
- **Keyword rules are brittle.** Operators will write keyword lists that miss paraphrases. This is the honest
  baseline LiteLLM also starts from. Semantic matching could come later as another attribute.
- **More configuration surface.** Each endpoint now has three related settings (routing strategy, groups, fallback).
  Validation tries to make bad combinations impossible to save.
- **It can be done in user space** with one endpoint per tier and a client-side router. It cannot be done in user
  space while keeping a single endpoint name, a single trace, and the gateway's guardrails and budgets in front of the
  decision. Those are the reasons it belongs in the gateway.

# Alternatives

**Rules route to other endpoints instead of groups.** `route_to: frontier-endpoint` would compose existing endpoints
and need no new mapping field. But each target endpoint has its own guardrails, budgets, usage tracking and experiment,
so one request would be governed by two endpoints' policies, and endpoints could form cycles. Groups inside one
endpoint keep a single policy boundary.

**The operator DSL** (Option A above) is covered in "Config shape: full examples of both options".

**A string expression DSL** (for example CEL, or a small grammar). This is a third shape, with the same `routing_config`
as Option A but written as one string per rule:

```yaml
routing_config:
  default_group: budget
  rules:
    - when: "estimated_input_tokens > 8000 || (has_tools && message_count >= 6)"
      route_to: frontier
    - when: "last_user_message.contains_any(['prove', 'step by step'])"
      route_to: frontier
```

This is the most compact form and allows OR and nesting. It also needs a parser, error messages with positions, a sandboxing
story, and a UI that either embeds a code editor or round-trips text to form fields. CEL would add a new dependency
(`cel-python`). The structured form above can express the same rules with one extra rule per OR branch, and it maps
directly to proto fields and form controls. If the structured form turns out to be too limiting, a `when` expression
can be added later as an alternative to `conditions` without breaking anything.

| Criterion                    | B: structured conditions (proposed) | A: operator DSL      | String DSL (CEL etc.) | Arbitrary JSON path |
| :--------------------------- | :---------------------------------- | :------------------- | :-------------------- | :------------------ |
| Validation when saved        | Full, per condition                 | Full, per tree node  | Parse only            | Weak                |
| Proto / storage shape        | Flat messages                       | Recursive message    | One string            | One string          |
| UI form editing              | Natural                             | Tree editor          | Code editor           | Medium              |
| OR / nesting                 | Via multiple rules                  | Yes                  | Yes                   | Depends             |
| Works across payload formats | Yes (normalized attributes)         | Yes                  | Yes                   | No: per format      |
| New dependencies             | None                                | None                 | Likely (`cel-python`) | `jsonpath` lib      |

**Arbitrary JSON-path conditions on the body** (`$.messages[-1].content`). This is flexible, but every rule then
depends on one payload format. A rule written for OpenAI chat silently never matches Anthropic Messages, so the same
endpoint behaves differently by entry point. Normalized attributes avoid that.

**A client-supplied task header** (`X-MLflow-Task: reasoning`). I proposed this earlier in the issue. As the
maintainers pointed out, a client that knows the task can already call a different endpoint, so the header adds little
and goes against hiding routing from clients. It is dropped from this RFC.

**Do nothing.** Users keep building routers outside the gateway, or keep one endpoint per tier.

# Adoption strategy

The change is opt-in and backward compatible. `routing_strategy` defaults to unset, and existing endpoints,
`REQUEST_BASED_TRAFFIC_SPLIT` and fallback behave exactly as they do today. The migration only adds nullable columns.
An existing traffic-split endpoint can be converted by setting `routing_strategy: RULE_BASED`, putting all its PRIMARY
models in one group, and naming that group as `default_group`. The behavior stays the same, and rules can then be added
one at a time.

# Future phases (not part of this RFC)

These notes only show that Phase 1 doesn't block the later phases. Each will get its own RFC.

- **Phase 2: adaptive selection within a group.** Replace the static weighted pick inside a group with a policy driven
  by latency and error rate. Following [dannyboland's notes](https://github.com/mlflow/mlflow/issues/24491) from
  building a latency-routing sidecar, each server process can keep its own EWMAs, so no shared metrics store is needed.
  A traffic floor (degraded models keep a small, shrinking share) can replace circuit breakers and also act as a
  health check. This plugs in behind the group abstraction above as a different group provider.
- **Phase 3: session stickiness.** Make it stateless: the response reports the group and model it used, the client
  sends that back on follow-up turns, and the pin is dropped if that model is failing. This avoids server-side session
  state.
- **Classifier attribute.** An optional `COMPLEXITY_TIER` attribute filled in by a heuristic scorer, or a small model
  called through another gateway endpoint, would let the same rule engine express OpenRouter- and LiteLLM-style
  routing.

# Open questions

1. Should the selected group and rule also be returned as a response header (for example `x-mlflow-routing-group`)?
   That helps debugging without tracing and is the hook Phase 3 stickiness needs. It does expose routing decisions to
   clients.
2. Is `ESTIMATED_INPUT_TOKENS` the right name, given it is an estimate? An alternative is `INPUT_CHARS`, which is exact
   and leaves the conversion to the operator.
3. Should fallback be allowed to try other groups as a last resort (configurable), or is the shared FALLBACK chain
   enough?
4. Are 50 rules and 100 keywords per condition the right limits?

# AI disclosure

I used an LLM to survey the MLflow gateway code (`_create_provider`, `TrafficRouteProvider`, `FallbackProvider`, the
gateway store mixin and DB models), to summarize the public docs of OpenRouter, LiteLLM and Portkey for the comparison
table, and to produce a first draft of the Detailed design and Alternatives sections. I then reviewed and edited the
whole document. The design decisions (groups instead of endpoint targets, structured conditions instead of a DSL,
missing attribute = false, no cross-group fallback) are mine, and I can defend them.
