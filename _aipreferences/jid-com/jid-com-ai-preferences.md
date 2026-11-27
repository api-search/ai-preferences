---
api_specs:
- filename: jid-com-monitors-api-openapi.yml
  format: yaml
  label: jid-com Monitors API
  slug: jid-com-monitors-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/jid-com/openapi/jid-com-monitors-api-openapi.yml
- filename: jid-com-qualify-api-openapi.yml
  format: yaml
  label: jid-com Qualify API
  slug: jid-com-qualify-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/jid-com/openapi/jid-com-qualify-api-openapi.yml
- filename: jid-com-screen-api-openapi.yml
  format: yaml
  label: jid-com Screen API
  slug: jid-com-screen-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/jid-com/openapi/jid-com-screen-api-openapi.yml
- filename: jid-com-search-api-openapi.yml
  format: yaml
  label: jid-com Search API
  slug: jid-com-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/jid-com/openapi/jid-com-search-api-openapi.yml
- filename: jid-com-signal-api-openapi.yml
  format: yaml
  label: jid-com Signal API
  slug: jid-com-signal-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/jid-com/openapi/jid-com-signal-api-openapi.yml
- filename: jid-com-verify-api-openapi.yml
  format: yaml
  label: jid-com Verify API
  slug: jid-com-verify-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/jid-com/openapi/jid-com-verify-api-openapi.yml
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
    stance: conditional
    text: use data obtained through the API or MCP server as allowed by the API and MCP Terms
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: https://jid.com/llms.txt
    x-probed: https://jid.com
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
name: jid-com
provenance_date: '2026-11-09'
provider_name: jid-com
provider_slug: jid-com
slug: jid-com-ai-preferences
source_date: '2026-11-09'
source_filename: jid-com-ai-preferences.yml
source_heading: AI Preferences
source_page: https://jid.com/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: jid-com\naid: jid-com\nurl: https://jid.com/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: conditional\n  text: use data obtained through the API or MCP server as allowed by the API and MCP Terms\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: unstated\n  text: null\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://jid.com/llms.txt\n  x-probed: https://jid.com\n"
source_yaml_url: https://artifacts.apis.io/jid-com/ai-preferences/jid-com-ai-preferences.yml
stated_fields:
- ai_use
summary_line: 1 quoted statement, read from jid-com's own page on 2026-11-09.
synthetic: false
tags:
- Trust
- Artificial Intelligence
- Compliance
- Data
- Verification
---
