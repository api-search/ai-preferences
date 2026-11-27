---
api_specs:
- filename: atly-com-mcp.json
  format: json
  label: Atly API
  slug: atly-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/atly-com/openapi/atly-com-mcp.json
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: use or launch any automated system (including without limitation, "robots"and "spiders") to access the Site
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
    llms_txt_url: https://www.atly.com/llms.txt
    x-probed: https://www.atly.com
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
name: Atly
provenance_date: '2026-11-09'
provider_name: Atly
provider_slug: atly-com
slug: atly-com-ai-preferences
source_date: '2026-11-09'
source_filename: atly-com-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.atly.com/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Atly\naid: atly-com\nurl: https://www.atly.com/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: use or launch any automated system (including without limitation, \"robots\"and \"spiders\") to access the Site\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://www.atly.com/llms.txt\n  x-probed:\
  \ https://www.atly.com\n"
source_yaml_url: https://artifacts.apis.io/atly-com/ai-preferences/atly-com-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from Atly's own page on 2026-11-09.
synthetic: false
tags:
- Location
- Recommendations
- Artificial Intelligence
- Mapping
- Personalization
---
