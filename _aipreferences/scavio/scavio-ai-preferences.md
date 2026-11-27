---
api_specs:
- filename: scavio-openapi-generated.yml
  format: yaml
  label: Scavio API
  slug: scavio-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scavio/openapi/_ae-authored/scavio-openapi-generated.yml
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: conditional
    text: Send automated queries designed to overload or degrade the Service.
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
    llms_txt_url: https://scavio.dev/llms.txt
    x-probed: https://scavio.dev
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
name: Scavio
provenance_date: '2026-11-10'
provider_name: Scavio
provider_slug: scavio
slug: scavio-ai-preferences
source_date: '2026-11-10'
source_filename: scavio-ai-preferences.yml
source_heading: AI Preferences
source_page: https://scavio.dev/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Scavio\naid: scavio\nurl: https://scavio.dev/terms\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: conditional\n  text: Send automated queries designed to overload or degrade the Service.\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://scavio.dev/llms.txt\n  x-probed: https://scavio.dev\n"
source_yaml_url: https://artifacts.apis.io/scavio/ai-preferences/scavio-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from Scavio's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Web Scraping
- Data
- Artificial Intelligence
---
