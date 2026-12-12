
# Technical Sources and Research Notes

This document records official documentation, challenge requirements,
and technical findings used to design the TRP2 Routed Harness
and its Sim Hours incidents.

The purpose is to understand actual Pi and model-provider behaviour
before creating the Copperline simulation world.

---

## 1. Pi Extension API

**Official source:** https://docs.pi.dev/latest/extensions

### `pi.setModel(model)`

- Changes the active model in the current Pi session.
- The change is recorded in session history and restored when the session resumes.
- It does not change the configured default model for new sessions.
- Returns `false` if authentication is not configured for the provider.

### `model_select`

- Fires when the model changes through `/model`, model cycling, or `pi.setModel()`.
- Provides `event.model` (new model).
- Provides `event.previousModel` (previous model).
- Provides `event.source` (`"set"` or `"cycle"`).
- Model cycling can be triggered using `Ctrl+P`.
- Session restoration does not trigger this event.
- Extensions should initialize model-dependent state using `session_start` and `ctx.model`.

### `before_provider_request`

- Fires after the provider-specific payload is built and immediately before the request is sent.
- Provides access to the outgoing request payload.
- Returning `undefined` keeps the payload unchanged.
- Returning another value replaces the payload.
- Useful for investigating provider request serialization and cache-related behaviour.

### Relevance to TRP2

These APIs provide the foundation for model switching and observing provider requests inside the Pi extension.

**Unverified behaviour:** We must test whether changing models during an agent run affects the next LLM call in our pinned Pi version.

---

## 2. Anthropic Prompt Caching

**Official source:** https://platform.claude.com/docs/en/build-with-claude/prompt-caching

### Cache behaviour

- Default cache lifetime: 5 minutes.
- Optional cache lifetime: 1 hour at additional cost.
- Reusing cached content refreshes its lifetime.
- Cache reuse depends on matching the prompt prefix.

### Usage fields

- `cache_creation_input_tokens`: Tokens written to cache.
- `cache_read_input_tokens`: Tokens read from cache.
- `input_tokens`: Regular input tokens not read from or used to create cache.
- Total input tokens = cache-read + cache-creation + regular input tokens.
- Usage information can include separate 5-minute and 1-hour cache creation counts.
- The `cache_creation` object can contain:
  - `ephemeral_5m_input_tokens`
  - `ephemeral_1h_input_tokens`

### Pricing

- Pricing depends on the selected model.
- Standard 5-minute cache writes: 1.25x base input price.
- Standard 1-hour cache writes: 2x base input price.
- Standard cache reads: 0.1x base input price.
- Model-specific exceptions apply.

### Example: Claude Sonnet 4.5

- Input: $3 / million tokens.
- Output: $15 / million tokens.
- 5-minute cache write: $3.75 / million tokens.
- 1-hour cache write: $6 / million tokens.
- Cache read: $0.30 / million tokens.

**Official pricing source:** https://platform.claude.com/docs/en/about-claude/pricing

### Relevance to TRP2

These usage fields and pricing rules help estimate cache-related switching costs and compare estimated usage with actual provider usage.

**Important:** These example prices and multipliers must not be assumed to apply to every Anthropic model.

---

## 3. OpenAI Prompt Caching

**Official source:** https://developers.openai.com/api/docs/guides/prompt-caching

### Cache behaviour

- Prompt caching is enabled by default for supported OpenAI models.
- Cache reuse requires an exact match of the eligible prompt prefix.
- A cache hit reuses previously computed key-value (KV) states.
- Cached states are stored on individual machines.
- Cache entries are not shared across organizations or regional processing boundaries.
- Cache lifetime and retention depend on the model.

### Pricing: GPT-5.6 and later

- Cache reads: 0.1x uncached input price.
- Cache reads for certain models: 0.05x.
- Cache writes with 30-minute retention: 1.25x.
- Cache writes with 12-hour retention: 2.5x.
- Exact prices depend on the model.

### Cache lifetime

- Default retention: 30 minutes.
- Optional retention: 12 hours in the Responses API.
- These options are model-specific, not universal.

### Cache measurement

- OpenAI reports cached-token usage in response usage information.
- GPT-5.6 and later report the exact eligible cached boundary.
- Earlier models round cached-token reporting down to a multiple of 128.

### Relevance to TRP2

- Switching models may prevent reuse of the previous model's cache.
- Cache reuse also depends on prefix matching, cache lifetime, and machine routing.
- The router should estimate possible cache losses before switching and compare estimates with actual usage.

**Important:** Model-specific cache behaviour, retention, and prices must be checked for the exact selected model.

---

## 4. OpenAI Observability and Usage

**Official source:** https://developers.openai.com/api/docs/guides/agents-api/observability

### Usage fields

- `input_tokens`: Total input tokens, including cached tokens.
- `input_tokens_details.cached_tokens`: Number of cached input tokens.
- `output_tokens`: Generated output tokens.
- `output_tokens_details.reasoning_tokens`: Reasoning tokens included in output tokens.
- `total_tokens`: Total recorded tokens.

### Usage limitations

- Usage is best-effort and can initially be null.
- Recorded usage may change as accounting arrives.
- A single turn may contain multiple model calls.
- Root-agent and subagent usage must be accounted for carefully.
- Agents API usage fields do not expose a separate cache-write count.
- Cached tokens are already included in `input_tokens`.

### Relevance to TRP2

- The router can use cached-token counts to measure cache reuse.
- Cached tokens must not be added again to total input tokens.
- Actual cost calculations must account for all model calls, retries, and applicable cache pricing.
- Missing usage data must not be interpreted as zero usage.

---

## 5. Copperline Challenge Brief

**Source:** 10 Academy TRP2 Week 1 Technical Challenge Brief.

**Company:** Copperline, a fictional Toronto payments company with 220 engineers.

### Challenge context

- Engineers use Pi as their coding agent.
- The challenge focuses on model routing inside Pi, not harness routing.
- The routing system selects models and reasoning effort for LLM calls and subtasks.
- Model switching can affect cache reuse and subsequent request costs.
- Task difficulty can change as an agent works.
- Quality drops after a routing decision must be detectable.

### Important challenge requirements

- Keep routing policy separate from the decision engine.
- Include at least two swappable decision engines, including one non-LLM engine.
- Estimate the cost of a model switch before switching.
- Record estimated and actual usage.
- Support routing between LLM calls and routing subtasks in fresh context.
- Preserve context integrity when models change.
- Use at least two runtime signals to step up to a stronger model.
- Provide explicit step-down behaviour.
- Give engineers visibility into routing decisions, costs, and model usage.
- Record routing decisions in JSONL traces.
- Provide a way to disable routing and pin one model.
- Pin the required Pi and Harbor versions.

### Relevance to Interim

The Copperline context will be used to create a realistic Sim Hours world with engineers, model providers, routing components, observability, CI, costs, and on-call responsibilities.

---

## 6. Research Still Required

The following work is not yet complete:

- Select the exact OpenAI and Anthropic models for the router.
- Record exact current input, output, cache-read, and cache-write prices for the selected models.
- Confirm that the selected models satisfy the challenge's minimum 3x price difference.
- Run Pi experiments and record observed behaviour separately from documentation findings.
- Verify model-switch behaviour using the pinned Pi version.
- Record any relevant provider or cache behaviour observed during testing.



---

### 6.1 Exact Model Pricing and Cache Comparison

**Research date:** 2026-12-11
**Pricing basis:** Standard API pricing, USD per million tokens (MTok).

#### Selected model candidates

**OpenAI**
- Provider: `openai`
- Model ID: `gpt-6-luna`
- Pi installed catalog name: GPT-6 Luna

**Anthropic**
- Provider: `anthropic`
- Model ID: `claude-sonnet-5-5`
- Pi installed catalog name: Claude Sonnet 5.5

#### Standard API pricing

| Pricing metric | OpenAI GPT-6 Luna | Anthropic Claude Sonnet 5.5 |
|---|---:|---:|
| Input | $0.10 | $2.00 |
| Output | $0.50 | $10.00 |
| Cache read | $0.01 | $0.10 |
| Short cache write | $0.125 (30 minutes) | $2.50 (5 minutes) |
| Extended cache write | $0.25 (12 hours) | $4.00 (1 hour) |

#### Price difference

- Input price ratio: 20x.
- Output price ratio: 20x.
- Both ratios exceed the challenge's minimum 3x price-difference requirement.

These are standard API prices. Actual cost can vary with processing mode, context length, regional pricing, and other applicable pricing conditions.

#### Prompt caching comparison

**OpenAI GPT-6 Luna**
- Prompt caching is automatic for supported requests.
- Cache reads cost $0.01 per million tokens.
- The documented cache-write options are 30 minutes and 12 hours.
- Cache reuse depends on eligible matching prompt prefixes and cache availability.

**Anthropic Claude Sonnet 5.5**
- Supports 5-minute and 1-hour prompt-cache lifetimes.
- Cache reads cost $0.10 per million tokens.
- The model-specific cache-read multiplier is 0.05x.
- Cache reuse depends on matching prompt prefixes and cache availability.

#### Pi compatibility audit

**Installed Pi version:** `1.8.0`

The read-only audit of the installed Pi model catalog confirmed:

- `openai / gpt-6-luna` exists in the bundled model catalog.
- Its API protocol is `openai-responses`.
- The OpenAI provider integration is available.

- `anthropic / claude-sonnet-5-5` exists in the bundled model catalog.
- Its API protocol is `anthropic-messages`.
- The Anthropic provider integration is available.

**Compatibility conclusion:** Both candidate models are compatible with the installed Pi `1.8.0` catalog.

**Limitation:** The TRP2 project does not yet contain its own Pi version pin. Compatibility with a future project-pinned version must be checked after that version is selected.

#### Official provider sources

**OpenAI**
- Model pricing: https://developers.openai.com/api/docs/models/gpt-6-luna
- API pricing: https://developers.openai.com/api/docs/pricing
- Prompt caching: https://developers.openai.com/api/docs/guides/prompt-caching

**Anthropic**
- Model pricing: https://platform.claude.com/docs/en/about-claude/pricing
- Prompt caching: https://platform.claude.com/docs/en/build-with-claude/prompt-caching

#### Research status

- Exact candidate model IDs: Verified in installed Pi catalog.
- Provider integrations: Verified.
- API protocols: Verified.
- Standard input/output prices: Verified against official provider documentation.
- Cache-read and cache-write prices: Verified against official provider documentation.
- Minimum 3x price difference: Satisfied.
- Project-level Pi version pin: Pending.
- Live provider API experiments: Not performed.
- Actual cache reuse and model-switch behaviour: Not experimentally verified.
- Final model selection for Copperline: Pending architecture review.



---



## 7. Brier Score Reference

**Status:** Reviewed

### Official Interim Reference

**Brier 1950**

Glenn W. Brier (1950).
Verification of forecasts expressed in terms of probability.
Monthly Weather Review, 78(1), 1â€?.

https://doi.org/10.1175/1520-0493(1950)078<0001:VOFEIT>2.0.CO;2

**Relevance to Week 1:**
The official Interim names this reference as the basis
for evaluating our probability predictions using
the Brier score.

### Supplementary Reference

Jolliffe, I. T., & Stephenson, D. B. (2008).
Proper Scores for Probability Forecasts Can Never Be Equitable.
Monthly Weather Review.

https://doi.org/10.1175/2007MWR2194.1

### Key Concepts

- The Brier score evaluates probabilistic forecasts.
- Binary outcomes are represented as 1 (event occurred)
  or 0 (event did not occur).
- The binary Brier score is (p - o)^2.
- The overall score is the mean of individual squared errors.
- A lower score indicates better forecasting accuracy.
- A perfect score is 0.

### Application to Week 1

Record probabilities in PREDICTIONS.md before
observing the outcomes of our Pi experiments.
Evaluate predictions against the actual outcomes.

**Evidence:** Official reference identified in the
TRP2 Week 1 Interim instructions. Supplementary
academic reference recorded.

## 8. Own Observations and Experiments

No experimental results are recorded yet.

We will add actual observations only after running and verifying the relevant tests.

### Experiment record template

**Experiment:**

**Date:**

**Pi version:**

**Provider and model:**

**Steps performed:**

1.
2.
3.

**Expected behaviour:**

**Actual observed behaviour:**

**Evidence:** (logs, traces, screenshots, or test output)

**Conclusion:**

---

## 9. Source Collection Status

| Source | Status |
|---|---|
| Pi Extension API | Documentation reviewed |
| Anthropic documentation | Documentation reviewed |
| OpenAI Prompt Caching | Documentation reviewed |
| OpenAI Observability | Documentation reviewed |
| Copperline challenge brief | Reviewed |
| Own Pi tests and runs | Pending |
| Exact selected-model pricing comparison | Pending |
| Brier scoring reference | Reviewed |

This document distinguishes official documentation findings from experimental observations.
