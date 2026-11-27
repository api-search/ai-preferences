---
api_specs:
- filename: askedthrice-com-embeds-api-openapi.yml
  format: yaml
  label: Asked Thrice Embeds API
  slug: askedthrice-com-embeds-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/askedthrice-com/openapi/askedthrice-com-embeds-api-openapi.yml
- filename: askedthrice-com-scans-api-openapi.yml
  format: yaml
  label: Asked Thrice Scans API
  slug: askedthrice-com-scans-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/askedthrice-com/openapi/askedthrice-com-scans-api-openapi.yml
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: Do not try to get around rate limits, resell access unless you are on a plan that says you can, scrape the site wholesale, or use it to build a competing dataset.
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
    llms_txt_url: https://askedthrice.com/llms.txt
    x-probed: https://askedthrice.com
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
name: Asked Thrice
provenance_date: '2026-11-09'
provider_name: Asked Thrice
provider_slug: askedthrice-com
slug: askedthrice-com-ai-preferences
source_date: '2026-11-09'
source_filename: askedthrice-com-ai-preferences.yml
source_heading: AI Preferences
source_page: https://askedthrice.com/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Asked Thrice\naid: askedthrice-com\nurl: https://askedthrice.com/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: Do not try to get around rate limits, resell access unless you are on a plan that says you can, scrape the\n    site wholesale, or use it to build a competing dataset.\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n\
  \  ai_txt_url: null\n  llms_txt_url: https://askedthrice.com/llms.txt\n  x-probed: https://askedthrice.com\n"
source_yaml_url: https://artifacts.apis.io/askedthrice-com/ai-preferences/askedthrice-com-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from Asked Thrice's own page on 2026-11-09.
synthetic: false
tags:
- Artificial Intelligence
- Visibility
- Audit
- Generative AI
- Brand Analytics
---
