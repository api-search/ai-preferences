---
api_specs:
- filename: trustboost-dev-budget-api-openapi.yml
  format: yaml
  label: TrustBoost PII Sanitizer Budget API
  slug: trustboost-dev-budget-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trustboost-dev/openapi/trustboost-dev-budget-api-openapi.yml
- filename: trustboost-dev-health-api-openapi.yml
  format: yaml
  label: TrustBoost PII Sanitizer Health API
  slug: trustboost-dev-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trustboost-dev/openapi/trustboost-dev-health-api-openapi.yml
- filename: trustboost-dev-mcp-api-openapi.yml
  format: yaml
  label: TrustBoost PII Sanitizer MCP API
  slug: trustboost-dev-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trustboost-dev/openapi/trustboost-dev-mcp-api-openapi.yml
- filename: trustboost-dev-message-api-openapi.yml
  format: yaml
  label: TrustBoost PII Sanitizer Message API
  slug: trustboost-dev-message-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trustboost-dev/openapi/trustboost-dev-message-api-openapi.yml
- filename: trustboost-dev-sanitize-api-openapi.yml
  format: yaml
  label: TrustBoost PII Sanitizer Sanitize API
  slug: trustboost-dev-sanitize-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trustboost-dev/openapi/trustboost-dev-sanitize-api-openapi.yml
- filename: trustboost-dev-score-api-openapi.yml
  format: yaml
  label: TrustBoost PII Sanitizer Score API
  slug: trustboost-dev-score-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trustboost-dev/openapi/trustboost-dev-score-api-openapi.yml
- filename: trustboost-dev-verify-api-openapi.yml
  format: yaml
  label: TrustBoost PII Sanitizer Verify API
  slug: trustboost-dev-verify-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trustboost-dev/openapi/trustboost-dev-verify-api-openapi.yml
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: unstated
    text: null
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: allowed
    text: Your text is sent to OpenAI GPT-4o-mini for PII redaction
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: true
    llms_txt_url: https://api.trustboost.dev/llms.txt
    x-probed: https://api.trustboost.dev
  train_ai:
    stance: unstated
    text: null
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: TrustBoost PII Sanitizer
provenance_date: '2026-11-10'
provider_name: TrustBoost PII Sanitizer
provider_slug: trustboost-dev
slug: trustboost-dev-ai-preferences
source_date: '2026-11-10'
source_filename: trustboost-dev-ai-preferences.yml
source_heading: AI Preferences
source_page: https://github.com/teodorofodocrispin-cmyk/TrustBoost-PII-Sanitizer/blob/main/PRIVACY.md
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: TrustBoost PII Sanitizer\naid: trustboost-dev\nurl: https://github.com/teodorofodocrispin-cmyk/TrustBoost-PII-Sanitizer/blob/main/PRIVACY.md\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: allowed\n  text: Your text is sent to OpenAI GPT-4o-mini for PII redaction\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: unstated\n  text: null\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: true\n  ai_txt_url: null\n  llms_txt_url: https://api.trustboost.dev/llms.txt\n\
  \  x-probed: https://api.trustboost.dev\n"
source_yaml_url: https://artifacts.apis.io/trustboost-dev/ai-preferences/trustboost-dev-ai-preferences.yml
stated_fields:
- ai_use
summary_line: 1 quoted statement, read from TrustBoost PII Sanitizer's own page on 2026-11-10.
synthetic: false
tags:
- Privacy
- PII Redaction
- Data Protection
- LLM Security
- AI Safety
- Agents
- A2A
- MCP
- x402
- Agentic Commerce
- Solana
- Compliance
- Agent-Native
---
