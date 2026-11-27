---
api_specs:
- filename: scrollport-com-openapi-generated.yml
  format: yaml
  label: scrollport-com API
  slug: scrollport-com-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scrollport-com/openapi/_ae-authored/scrollport-com-openapi-generated.yml
claim_count: 3
description: ''
doc:
  agent_actions:
    stance: allowed
    text: Your agent acts with the access and spending authority you give it.
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: conditional
    text: Your agent acts with the access and spending authority you give it.
  ai_use:
    stance: unstated
    text: null
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: https://scrollport.com/llms.txt
    x-probed: https://scrollport.com
  train_ai:
    stance: prohibited
    text: use inputs or outputs to train or improve a competing model, except where the law expressly permits it
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: scrollport-com
provenance_date: '2026-11-10'
provider_name: scrollport-com
provider_slug: scrollport-com
slug: scrollport-com-ai-preferences
source_date: '2026-11-10'
source_filename: scrollport-com-ai-preferences.yml
source_heading: AI Preferences
source_page: https://scrollport.com/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: scrollport-com\naid: scrollport-com\nurl: https://scrollport.com/terms\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: use inputs or outputs to train or improve a competing model, except where the law expressly permits it\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: allowed\n  text: Your agent acts with the access and spending authority you give it.\nagent_purchases:\n  stance: conditional\n  text: Your agent acts with the access and spending authority you give\
  \ it.\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://scrollport.com/llms.txt\n  x-probed: https://scrollport.com\n"
source_yaml_url: https://artifacts.apis.io/scrollport-com/ai-preferences/scrollport-com-ai-preferences.yml
stated_fields:
- train_ai
- agent_actions
- agent_purchases
summary_line: 3 quoted statements, read from scrollport-com's own page on 2026-11-10.
synthetic: false
tags:
- AI Agents
- API Tools
- Pay-per-use
- Search
- Web Scraping
---
