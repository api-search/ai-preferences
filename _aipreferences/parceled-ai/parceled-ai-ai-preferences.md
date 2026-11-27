---
api_specs:
- filename: parceled-ai-account-api-openapi.yml
  format: yaml
  label: parceled-ai Account API
  slug: parceled-ai-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/parceled-ai/openapi/parceled-ai-account-api-openapi.yml
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: unstated
    text: null
  agent_onboarding:
    stance: allowed
    text: Anonymous accounts may be created via POST /api/v1/accounts without an email address.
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
    llms_txt_url: https://www.parceled.ai/llms.txt
    x-probed: https://parceled.ai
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
name: parceled-ai
provenance_date: '2026-11-10'
provider_name: parceled-ai
provider_slug: parceled-ai
slug: parceled-ai-ai-preferences
source_date: '2026-11-10'
source_filename: parceled-ai-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.parceled.ai/tos
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: parceled-ai\naid: parceled-ai\nurl: https://www.parceled.ai/tos\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: allowed\n  text: Anonymous accounts may be created via POST /api/v1/accounts without an email address.\nagent_actions:\n  stance: unstated\n  text: null\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://www.parceled.ai/llms.txt\n  x-probed: https://parceled.ai\n"
source_yaml_url: https://artifacts.apis.io/parceled-ai/ai-preferences/parceled-ai-ai-preferences.yml
stated_fields:
- agent_onboarding
summary_line: 1 quoted statement, read from parceled-ai's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Real Estate
- Data API
- Mapping
- Artificial Intelligence
---
