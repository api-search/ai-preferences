---
api_specs:
- filename: carta-openapi-generated.yml
  format: yaml
  label: Carta API
  slug: carta-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/carta/openapi/_ae-authored/carta-openapi-generated.yml
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: or use “bots,” “spiders,” or similar data gathering and extraction tools or methods in connection with the Content (through use of manual or automated means)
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
    x-probed: https://carta.com
  train_ai:
    stance: prohibited
    text: use the Content or any data, output, or other information received or derived from the Content, to directly or indirectly create, train, test or otherwise improve any machine learning algorithms or artificial intelligence system
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Carta
provenance_date: '2026-11-09'
provider_name: Carta
provider_slug: carta
slug: carta-ai-preferences
source_date: '2026-11-09'
source_filename: carta-ai-preferences.yml
source_heading: AI Preferences
source_page: https://carta.com/legal/terms-agreements/terms-service/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Carta\naid: carta\nurl: https://carta.com/legal/terms-agreements/terms-service/\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: use the Content or any data, output, or other information received or derived from the Content, to directly\n    or indirectly create, train, test or otherwise improve any machine learning algorithms or artificial intelligence\n    system\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: or use “bots,” “spiders,” or similar\
  \ data gathering and extraction tools or methods in connection with the\n    Content (through use of manual or automated means)\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://carta.com\n"
source_yaml_url: https://artifacts.apis.io/carta/ai-preferences/carta-ai-preferences.yml
stated_fields:
- train_ai
- agent_actions
summary_line: 2 quoted statements, read from Carta's own page on 2026-11-09.
synthetic: false
tags:
- Equity Management
- Cap Table
- 409A Valuations
- Fund Administration
- Employee Equity
- Investor Portfolio
- Private Markets
- Fintech
- Startups
---
