---
api_specs:
- filename: food-and-drug-administration-animal-veterinary-api-openapi.yml
  format: yaml
  label: Food and Drug Administration Animal & Veterinary API
  slug: food-and-drug-administration-animal-veterinary-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/food-and-drug-administration/openapi/food-and-drug-administration-animal-veterinary-api-openapi.yml
- filename: food-and-drug-administration-device-api-openapi.yml
  format: yaml
  label: Food and Drug Administration Device API
  slug: food-and-drug-administration-device-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/food-and-drug-administration/openapi/food-and-drug-administration-device-api-openapi.yml
- filename: food-and-drug-administration-drug-api-openapi.yml
  format: yaml
  label: Food and Drug Administration Drug API
  slug: food-and-drug-administration-drug-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/food-and-drug-administration/openapi/food-and-drug-administration-drug-api-openapi.yml
- filename: food-and-drug-administration-food-api-openapi.yml
  format: yaml
  label: Food and Drug Administration Food API
  slug: food-and-drug-administration-food-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/food-and-drug-administration/openapi/food-and-drug-administration-food-api-openapi.yml
- filename: food-and-drug-administration-other-api-openapi.yml
  format: yaml
  label: Food and Drug Administration Other API
  slug: food-and-drug-administration-other-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/food-and-drug-administration/openapi/food-and-drug-administration-other-api-openapi.yml
- filename: food-and-drug-administration-tobacco-api-openapi.yml
  format: yaml
  label: Food and Drug Administration Tobacco API
  slug: food-and-drug-administration-tobacco-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/food-and-drug-administration/openapi/food-and-drug-administration-tobacco-api-openapi.yml
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: unstated
    text: null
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
    x-probed: https://www.fda.gov
  train_ai:
    stance: conditional
    text: Any data/information suppliers who wish to extract GMDN Content from this site in order to use it as a basis for creating and supporting commercial services such as alternative categorization, alternative GMDN Term assignment, mapping to other categorizations or ontologies, or for AI training purposes, must first obtain an appropriate license from The GMDN Agency.
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Food and Drug Administration
provenance_date: '2026-11-09'
provider_name: Food and Drug Administration
provider_slug: food-and-drug-administration
slug: food-and-drug-administration-ai-preferences
source_date: '2026-11-09'
source_filename: food-and-drug-administration-ai-preferences.yml
source_heading: AI Preferences
source_page: https://open.fda.gov/terms/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Food and Drug Administration\naid: food-and-drug-administration\nurl: https://open.fda.gov/terms/\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: conditional\n  text: Any data/information suppliers who wish to extract GMDN Content from this site in order to use it as a basis\n    for creating and supporting commercial services such as alternative categorization, alternative GMDN Term assignment,\n    mapping to other categorizations or ontologies, or for AI training purposes, must first obtain an appropriate\n    license from The GMDN Agency.\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance:\
  \ unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: unstated\n  text: null\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://www.fda.gov\n"
source_yaml_url: https://artifacts.apis.io/food-and-drug-administration/ai-preferences/food-and-drug-administration-ai-preferences.yml
stated_fields:
- train_ai
summary_line: 1 quoted statement, read from Food and Drug Administration's own page on 2026-11-09.
synthetic: false
tags:
- Drugs
- Devices
- Federal Government
- Food Safety
- Public Data
- Recalls
- Adverse Events
---
