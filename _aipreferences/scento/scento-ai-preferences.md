---
api_specs:
- filename: scento-contrast-api-openapi.yml
  format: yaml
  label: Scento Compendium API Contrast API
  slug: scento-contrast-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scento/openapi/scento-contrast-api-openapi.yml
- filename: scento-perfume-portrait-api-openapi.yml
  format: yaml
  label: Scento Compendium API Perfume portrait API
  slug: scento-perfume-portrait-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scento/openapi/scento-perfume-portrait-api-openapi.yml
- filename: scento-scent-neighbours-api-openapi.yml
  format: yaml
  label: Scento Compendium API Scent neighbours API
  slug: scento-scent-neighbours-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scento/openapi/scento-scent-neighbours-api-openapi.yml
- filename: scento-search-the-compendium-api-openapi.yml
  format: yaml
  label: Scento Compendium API Search the Compendium API
  slug: scento-search-the-compendium-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scento/openapi/scento-search-the-compendium-api-openapi.yml
- filename: scento-get-a-perfume-s-notes-and-profile-api-openapi.yml
  format: yaml
  label: Scento Compendium API Get a perfume's notes and profile API
  slug: scento-get-a-perfume-s-notes-and-profile-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scento/openapi/scento-get-a-perfume-s-notes-and-profile-api-openapi.yml
- filename: scento-search-perfumes-houses-and-notes-api-openapi.yml
  format: yaml
  label: Scento Compendium API Search perfumes, houses and notes API
  slug: scento-search-perfumes-houses-and-notes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scento/openapi/scento-search-perfumes-houses-and-notes-api-openapi.yml
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: conditional
    text: You may not overload it with automated requests
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: allowed
    text: to let an AI assistant answer perfume questions
  signals:
    ai_txt_url: null
    aipref_header: true
    content_signals: true
    llms_txt_url: https://www.scento.com/llms.txt
    x-probed: https://www.scento.com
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
name: Scento Compendium API
provenance_date: '2026-11-10'
provider_name: Scento Compendium API
provider_slug: scento
slug: scento-ai-preferences
source_date: '2026-11-10'
source_filename: scento-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.scento.com/terms-of-service
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Scento Compendium API\naid: scento\nurl: https://www.scento.com/terms-of-service\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: allowed\n  text: to let an AI assistant answer perfume questions\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: conditional\n  text: You may not overload it with automated requests\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: true\n  content_signals: true\n  ai_txt_url: null\n  llms_txt_url: https://www.scento.com/llms.txt\n\
  \  x-probed: https://www.scento.com\n"
source_yaml_url: https://artifacts.apis.io/scento/ai-preferences/scento-ai-preferences.yml
stated_fields:
- ai_use
- agent_actions
summary_line: 2 quoted statements, read from Scento Compendium API's own page on 2026-11-10.
synthetic: false
tags:
- Company
- E-Commerce
- Fragrance
- Decant
---
