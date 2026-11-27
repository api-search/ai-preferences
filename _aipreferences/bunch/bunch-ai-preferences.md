---
api_specs:
- filename: joinbunch-com-files-api-openapi.yml
  format: yaml
  label: Bunch Files API
  slug: joinbunch-com-files-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bunch/openapi/joinbunch-com-files-api-openapi.yml
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: You may not scrape the Digital Platform for data or information or use similar extraction tools.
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
    x-probed: https://www.bunch.capital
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
name: Bunch
provenance_date: '2026-11-09'
provider_name: Bunch
provider_slug: bunch
slug: bunch-ai-preferences
source_date: '2026-11-09'
source_filename: bunch-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.bunch.capital/legal/terms-and-conditions
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Bunch\naid: bunch\nurl: https://www.bunch.capital/legal/terms-and-conditions\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: You may not scrape the Digital Platform for data or information or use similar extraction tools.\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://www.bunch.capital\n"
source_yaml_url: https://artifacts.apis.io/bunch/ai-preferences/bunch-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from Bunch's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Fintech
- Private Markets
- Fund Administration
- Fund Operations
- Venture Capital
- Private Equity
- SPV
- Artificial Intelligence
- Fund Management
---
