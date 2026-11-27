---
api_specs:
- filename: amzscout-net-discovery-api-openapi.yml
  format: yaml
  label: AMZScout Discovery API
  slug: amzscout-net-discovery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amzscout-net/openapi/amzscout-net-discovery-api-openapi.yml
- filename: amzscout-net-dispatch-api-openapi.yml
  format: yaml
  label: AMZScout Dispatch API
  slug: amzscout-net-dispatch-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amzscout-net/openapi/amzscout-net-dispatch-api-openapi.yml
- filename: amzscout-net-tools-api-openapi.yml
  format: yaml
  label: AMZScout Tools API
  slug: amzscout-net-tools-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amzscout-net/openapi/amzscout-net-tools-api-openapi.yml
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: Scrape, spider, or use automated tools or software to extract data from the Site or from the Services (except as expressly allowed)
  agent_onboarding:
    stance: prohibited
    text: You must create your account manually and cannot use any automated tools besides your browser's auto-complete feature.
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: unstated
    text: null
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: true
    llms_txt_url: https://amzscout.net/llms.txt
    x-probed: https://amzscout.net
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
name: AMZScout
provenance_date: '2026-11-09'
provider_name: AMZScout
provider_slug: amzscout-net
slug: amzscout-net-ai-preferences
source_date: '2026-11-09'
source_filename: amzscout-net-ai-preferences.yml
source_heading: AI Preferences
source_page: https://amzscout.net/terms-of-use/?r=footer
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: AMZScout\naid: amzscout-net\nurl: https://amzscout.net/terms-of-use/?r=footer\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: prohibited\n  text: You must create your account manually and cannot use any automated tools besides your browser's auto-complete\n    feature.\nagent_actions:\n  stance: prohibited\n  text: Scrape, spider, or use automated tools or software to extract data from the Site or from the Services (except\n    as expressly allowed)\nagent_purchases:\n\
  \  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: true\n  ai_txt_url: null\n  llms_txt_url: https://amzscout.net/llms.txt\n  x-probed: https://amzscout.net\n"
source_yaml_url: https://artifacts.apis.io/amzscout-net/ai-preferences/amzscout-net-ai-preferences.yml
stated_fields:
- agent_onboarding
- agent_actions
summary_line: 2 quoted statements, read from AMZScout's own page on 2026-11-09.
synthetic: false
tags:
- Amazon
- FBA
- Product Research
- Software-as-a-Service
- E-Commerce
- Company
---
