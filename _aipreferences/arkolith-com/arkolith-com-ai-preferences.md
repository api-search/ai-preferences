---
api_specs:
- filename: arkolith-com-funds-api-openapi.yml
  format: yaml
  label: Arkolith Funds API
  slug: arkolith-com-funds-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/arkolith-com/openapi/arkolith-com-funds-api-openapi.yml
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: Scrape, bulk-extract, or mirror the Service except through your permitted metered API access.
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
    llms_txt_url: https://arkolith.com/llms.txt
    x-probed: https://arkolith.com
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
name: Arkolith
provenance_date: '2026-11-09'
provider_name: Arkolith
provider_slug: arkolith-com
slug: arkolith-com-ai-preferences
source_date: '2026-11-09'
source_filename: arkolith-com-ai-preferences.yml
source_heading: AI Preferences
source_page: https://arkolith.com/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Arkolith\naid: arkolith-com\nurl: https://arkolith.com/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: Scrape, bulk-extract, or mirror the Service except through your permitted metered API access.\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://arkolith.com/llms.txt\n  x-probed: https://arkolith.com\n"
source_yaml_url: https://artifacts.apis.io/arkolith-com/ai-preferences/arkolith-com-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from Arkolith's own page on 2026-11-09.
synthetic: false
tags:
- Finance
- Market Data
- SEC
- MCP
---
