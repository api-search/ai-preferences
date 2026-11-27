---
api_specs:
- filename: immobilienscout24-openapi-generated.yml
  format: yaml
  label: ImmobilienScout24 API
  slug: immobilienscout24-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/immobilienscout24/openapi/_ae-authored/immobilienscout24-openapi-generated.yml
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: the Licensee shall not be permitted to use methods such as crawling, robots, spiders, screening or other technologies to access the ImmoScout24 Website or the ImmoScout24 database in order to obtain information.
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
    x-probed: https://www.immobilienscout24.de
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
name: ImmobilienScout24
provenance_date: '2026-11-09'
provider_name: ImmobilienScout24
provider_slug: immobilienscout24
slug: immobilienscout24-ai-preferences
source_date: '2026-11-09'
source_filename: immobilienscout24-ai-preferences.yml
source_heading: AI Preferences
source_page: https://api.immobilienscout24.de/terms-of-use/en/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: ImmobilienScout24\naid: immobilienscout24\nurl: https://api.immobilienscout24.de/terms-of-use/en/\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: the Licensee shall not be permitted to use methods such as crawling, robots, spiders, screening or other\n    technologies to access the ImmoScout24 Website or the ImmoScout24 database in order to obtain information.\nagent_purchases:\n  stance: unstated\n\
  \  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://www.immobilienscout24.de\n"
source_yaml_url: https://artifacts.apis.io/immobilienscout24/ai-preferences/immobilienscout24-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from ImmobilienScout24's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Real Estate
- Marketplace
- Germany
- Property Listings
- OAuth
- Search
- Construction Financing
---
