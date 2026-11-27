---
api_specs:
- filename: metadata-health-api-openapi.yml
  format: yaml
  label: Metadata Health API
  slug: metadata-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/metadata/openapi/metadata-health-api-openapi.yml
- filename: metadata-mcp-api-openapi.yml
  format: yaml
  label: Metadata MCP API
  slug: metadata-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/metadata/openapi/metadata-mcp-api-openapi.yml
claim_count: 3
description: ''
doc:
  agent_actions:
    stance: conditional
    text: include optional capabilities that enable the Services to receive and execute Customer-authorized instructions originating from external interfaces, orchestration layers, or agent frameworks
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: allowed
    text: The Services may include optional artificial intelligence or machine‑learning–assisted features
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: true
    llms_txt_url: https://metadata.io/llms.txt
    x-probed: https://metadata.io
  train_ai:
    stance: prohibited
    text: Customer Data and Content will not be used to train, fine‑tune, or otherwise develop the underlying AI models
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Metadata
provenance_date: '2026-11-10'
provider_name: Metadata
provider_slug: metadata
slug: metadata-ai-preferences
source_date: '2026-11-10'
source_filename: metadata-ai-preferences.yml
source_heading: AI Preferences
source_page: https://metadata.io/terms-of-use
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Metadata\naid: metadata\nurl: https://metadata.io/terms-of-use\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: Customer Data and Content will not be used to train, fine‑tune, or otherwise develop the underlying AI models\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: allowed\n  text: The Services may include optional artificial intelligence or machine‑learning–assisted features\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: conditional\n  text: include optional capabilities that enable the Services to receive and execute Customer-authorized\
  \ instructions\n    originating from external interfaces, orchestration layers, or agent frameworks\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: true\n  ai_txt_url: null\n  llms_txt_url: https://metadata.io/llms.txt\n  x-probed: https://metadata.io\n"
source_yaml_url: https://artifacts.apis.io/metadata/ai-preferences/metadata-ai-preferences.yml
stated_fields:
- train_ai
- ai_use
- agent_actions
summary_line: 3 quoted statements, read from Metadata's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Marketing
- Marketing Automation
- Demand Generation
- Advertising
- B2B
- Artificial Intelligence
- MCP
- AI Agents
- Paid Media
- Account Based Marketing
---
