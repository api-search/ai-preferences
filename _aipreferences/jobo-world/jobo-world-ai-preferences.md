---
api_specs:
- filename: jobo-world-openapi-generated.yml
  format: yaml
  label: jobo-world API
  slug: jobo-world-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/jobo-world/openapi/_ae-authored/jobo-world-openapi-generated.yml
claim_count: 3
description: ''
doc:
  agent_actions:
    stance: conditional
    text: Scrape, harvest, or collect data from the Services beyond the scope of your authorized API access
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
    llms_txt_url: https://jobo.world/llms.txt
    x-probed: https://jobo.world
  train_ai:
    stance: conditional
    text: Use Delivered Data to train general-purpose AI models made available to third parties (internal models such as matching and ranking are permitted — see Section 7)
  train_genai:
    stance: conditional
    text: Use Delivered Data to train general-purpose AI models made available to third parties (internal models such as matching and ranking are permitted — see Section 7)
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: jobo-world
provenance_date: '2026-11-09'
provider_name: jobo-world
provider_slug: jobo-world
slug: jobo-world-ai-preferences
source_date: '2026-11-09'
source_filename: jobo-world-ai-preferences.yml
source_heading: AI Preferences
source_page: https://jobo.world/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: jobo-world\naid: jobo-world\nurl: https://jobo.world/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: conditional\n  text: Use Delivered Data to train general-purpose AI models made available to third parties (internal models such\n    as matching and ranking are permitted — see Section 7)\ntrain_genai:\n  stance: conditional\n  text: Use Delivered Data to train general-purpose AI models made available to third parties (internal models such\n    as matching and ranking are permitted — see Section 7)\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n\
  \  stance: conditional\n  text: Scrape, harvest, or collect data from the Services beyond the scope of your authorized API access\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://jobo.world/llms.txt\n  x-probed: https://jobo.world\n"
source_yaml_url: https://artifacts.apis.io/jobo-world/ai-preferences/jobo-world-ai-preferences.yml
stated_fields:
- train_ai
- train_genai
- agent_actions
summary_line: 3 quoted statements, read from jobo-world's own page on 2026-11-09.
synthetic: false
tags:
- Job Data
- Recruiting
- Platform
- Data Infrastructure
---
