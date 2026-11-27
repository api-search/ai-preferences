---
api_specs:
- filename: ex-libris-almaws-api-openapi.yml
  format: yaml
  label: Ex Libris Almaws API
  slug: ex-libris-almaws-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ex-libris/openapi/ex-libris-almaws-api-openapi.yml
- filename: ex-libris-rapido-api-openapi.yml
  format: yaml
  label: Ex Libris Rapido API
  slug: ex-libris-rapido-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ex-libris/openapi/ex-libris-rapido-api-openapi.yml
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: Use, launch, or permit to be used any automated system, including without limitation “robots,” “crawlers,” “scrapers” or “spiders”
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
    x-probed: https://www.exlibrisgroup.com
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
name: Ex Libris
provenance_date: '2026-11-09'
provider_name: Ex Libris
provider_slug: ex-libris
slug: ex-libris-ai-preferences
source_date: '2026-11-09'
source_filename: ex-libris-ai-preferences.yml
source_heading: AI Preferences
source_page: https://developers.exlibrisgroup.com/about/terms/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Ex Libris\naid: ex-libris\nurl: https://developers.exlibrisgroup.com/about/terms/\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: Use, launch, or permit to be used any automated system, including without limitation “robots,” “crawlers,”\n    “scrapers” or “spiders”\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n\
  \  llms_txt_url: null\n  x-probed: https://www.exlibrisgroup.com\n"
source_yaml_url: https://artifacts.apis.io/ex-libris/ai-preferences/ex-libris-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from Ex Libris's own page on 2026-11-09.
synthetic: false
tags:
- Library
- Software
- Academic
- Cloud
- Solutions
---
