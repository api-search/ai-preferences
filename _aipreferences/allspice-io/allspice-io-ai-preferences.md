---
api_specs:
- filename: allspice-io-repos-api-openapi.yml
  format: yaml
  label: AllSpice.io Repos API
  slug: allspice-io-repos-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/allspice-io/openapi/allspice-io-repos-api-openapi.yml
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: or by deploying spiders, web-bots, screen-scrapers, or web crawlers, that may damage or adversely affect server or network capacity or Service infrastructure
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
    llms_txt_url: https://allspice.io/llms.txt
    x-probed: https://allspice.io
  train_ai:
    stance: conditional
    text: solely for AllSpice’s Cloud Service, train AllSpice’s Service algorithms and models to provide insights and design recommendations to the Customer but solely on the basis of Customer Data that has first been anonymized and aggregated by AllSpice
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: AllSpice.io
provenance_date: '2026-11-09'
provider_name: AllSpice.io
provider_slug: allspice-io
slug: allspice-io-ai-preferences
source_date: '2026-11-09'
source_filename: allspice-io-ai-preferences.yml
source_heading: AI Preferences
source_page: https://allspice.io/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: AllSpice.io\naid: allspice-io\nurl: https://allspice.io/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: conditional\n  text: solely for AllSpice’s Cloud Service, train AllSpice’s Service algorithms and models to provide insights\n    and design recommendations to the Customer but solely on the basis of Customer Data that has first been anonymized\n    and aggregated by AllSpice\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: or by deploying spiders, web-bots,\
  \ screen-scrapers, or web crawlers, that may damage or adversely affect\n    server or network capacity or Service infrastructure\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://allspice.io/llms.txt\n  x-probed: https://allspice.io\n"
source_yaml_url: https://artifacts.apis.io/allspice-io/ai-preferences/allspice-io-ai-preferences.yml
stated_fields:
- train_ai
- agent_actions
summary_line: 2 quoted statements, read from AllSpice.io's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Hardware
- Collaboration
- Artificial Intelligence
- Design
---
