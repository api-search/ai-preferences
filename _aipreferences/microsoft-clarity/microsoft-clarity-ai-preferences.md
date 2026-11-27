---
api_specs:
- filename: microsoft-clarity-data-export-api-openapi.yml
  format: yaml
  label: Microsoft Clarity Data Export API
  slug: microsoft-clarity-data-export-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/microsoft-clarity/openapi/microsoft-clarity-data-export-api-openapi.yml
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: You may not use web scraping, web harvesting, or web data extraction methods to extract data from the AI services.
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
    x-probed: https://clarity.microsoft.com
  train_ai:
    stance: prohibited
    text: You may not use the AI services, or data from the AI services, to create, train, or improve (directly or indirectly) any other AI service.
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Microsoft Clarity
provenance_date: '2026-11-10'
provider_name: Microsoft Clarity
provider_slug: microsoft-clarity
slug: microsoft-clarity-ai-preferences
source_date: '2026-11-10'
source_filename: microsoft-clarity-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.microsoft.com/en-us/legal/terms-of-use
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Microsoft Clarity\naid: microsoft-clarity\nurl: https://www.microsoft.com/en-us/legal/terms-of-use\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: You may not use the AI services, or data from the AI services, to create, train, or improve (directly or\n    indirectly) any other AI service.\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: You may not use web scraping, web harvesting, or web data extraction methods to extract data from the AI\n   \
  \ services.\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://clarity.microsoft.com\n"
source_yaml_url: https://artifacts.apis.io/microsoft-clarity/ai-preferences/microsoft-clarity-ai-preferences.yml
stated_fields:
- train_ai
- agent_actions
summary_line: 2 quoted statements, read from Microsoft Clarity's own page on 2026-11-10.
synthetic: false
tags:
- Analytics
- Heatmaps
- Session Recording
- Web Analytics
- Behavioral Analytics
- Product Analytics
- User Experience
- Data Export
- MCP
---
