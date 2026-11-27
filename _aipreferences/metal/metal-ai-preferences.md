---
api_specs:
- filename: metal-openapi-generated.yml
  format: yaml
  label: Metal API
  slug: metal-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/metal/openapi/_ae-authored/metal-openapi-generated.yml
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: use any robot, spider, search/retrieval application or other manual or automatic device to retrieve, harvest, index, "scrape," "data mine" or in any way gather Website or reproduce or circumvent the navigational structure or presentation of the Website without Sonar Labs's express prior written consent
  agent_onboarding:
    stance: prohibited
    text: use software or automated agents or scripts to produce multiple accounts on the Website
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: unstated
    text: null
  signals:
    ai_txt_url: null
    aipref_header: null
    content_signals: null
    llms_txt_url: null
    x-probed: https://metal.build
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
name: Metal
provenance_date: '2026-11-10'
provider_name: Metal
provider_slug: metal
slug: metal-ai-preferences
source_date: '2026-11-10'
source_filename: metal-ai-preferences.yml
source_heading: AI Preferences
source_page: https://metal.build/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Metal\naid: metal\nurl: https://metal.build/terms\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: prohibited\n  text: use software or automated agents or scripts to produce multiple accounts on the Website\nagent_actions:\n  stance: prohibited\n  text: use any robot, spider, search/retrieval application or other manual or automatic device to retrieve, harvest,\n    index, \"scrape,\" \"data mine\" or in any way gather Website or reproduce or circumvent the navigational\
  \ structure\n    or presentation of the Website without Sonar Labs's express prior written consent\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: null\n  content_signals: null\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://metal.build\n"
source_yaml_url: https://artifacts.apis.io/metal/ai-preferences/metal-ai-preferences.yml
stated_fields:
- agent_onboarding
- agent_actions
summary_line: 2 quoted statements, read from Metal's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Platform
- Cloud
- Developer Tools
- Web Applications
---
