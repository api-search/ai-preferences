---
api_specs:
- filename: plyrium-com-discovery-api-openapi.yml
  format: yaml
  label: Plyrium Discovery API
  slug: plyrium-com-discovery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/plyrium-com/openapi/plyrium-com-discovery-api-openapi.yml
- filename: plyrium-com-purchase-api-openapi.yml
  format: yaml
  label: Plyrium Purchase API
  slug: plyrium-com-purchase-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/plyrium-com/openapi/plyrium-com-purchase-api-openapi.yml
- filename: plyrium-com-verification-api-openapi.yml
  format: yaml
  label: Plyrium Verification API
  slug: plyrium-com-verification-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/plyrium-com/openapi/plyrium-com-verification-api-openapi.yml
claim_count: 2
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
    stance: unstated
    text: null
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: null
    x-probed: https://plyrium.com
  train_ai:
    stance: prohibited
    text: We do not use your customer data, voice samples, business information, or call recordings to train any third-party large language model, public AI system, or shared inference pool.
  train_genai:
    stance: prohibited
    text: We do not use your customer data, voice samples, business information, or call recordings to train any third-party large language model, public AI system, or shared inference pool.
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Plyrium
provenance_date: '2026-11-10'
provider_name: Plyrium
provider_slug: plyrium-com
slug: plyrium-com-ai-preferences
source_date: '2026-11-10'
source_filename: plyrium-com-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.plyrium.com/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Plyrium\naid: plyrium-com\nurl: https://www.plyrium.com/terms\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: We do not use your customer data, voice samples, business information, or call recordings to train any third-party\n    large language model, public AI system, or shared inference pool.\ntrain_genai:\n  stance: prohibited\n  text: We do not use your customer data, voice samples, business information, or call recordings to train any third-party\n    large language model, public AI system, or shared inference pool.\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n \
  \ stance: unstated\n  text: null\nagent_actions:\n  stance: unstated\n  text: null\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://plyrium.com\n"
source_yaml_url: https://artifacts.apis.io/plyrium-com/ai-preferences/plyrium-com-ai-preferences.yml
stated_fields:
- train_ai
- train_genai
summary_line: 2 quoted statements, read from Plyrium's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Agent Skills
- Supply Chain Security
- Software Provenance
- x402
- Agentic Commerce
- A2A
- MCP
- Field Service Management
- Home Services
---
