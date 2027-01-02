---
api_specs:
- filename: beyourcover-com-account-api-openapi.yml
  format: yaml
  label: BeYourCover Account API
  slug: beyourcover-com-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/beyourcover-com/openapi/beyourcover-com-account-api-openapi.yml
- filename: beyourcover-com-books-api-openapi.yml
  format: yaml
  label: BeYourCover Books API
  slug: beyourcover-com-books-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/beyourcover-com/openapi/beyourcover-com-books-api-openapi.yml
- filename: beyourcover-com-clients-api-openapi.yml
  format: yaml
  label: BeYourCover Clients API
  slug: beyourcover-com-clients-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/beyourcover-com/openapi/beyourcover-com-clients-api-openapi.yml
- filename: beyourcover-com-covers-api-openapi.yml
  format: yaml
  label: BeYourCover Covers API
  slug: beyourcover-com-covers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/beyourcover-com/openapi/beyourcover-com-covers-api-openapi.yml
- filename: beyourcover-com-jobs-api-openapi.yml
  format: yaml
  label: BeYourCover Jobs API
  slug: beyourcover-com-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/beyourcover-com/openapi/beyourcover-com-jobs-api-openapi.yml
- filename: beyourcover-com-service-api-openapi.yml
  format: yaml
  label: BeYourCover Service API
  slug: beyourcover-com-service-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/beyourcover-com/openapi/beyourcover-com-service-api-openapi.yml
- filename: beyourcover-com-templates-api-openapi.yml
  format: yaml
  label: BeYourCover Templates API
  slug: beyourcover-com-templates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/beyourcover-com/openapi/beyourcover-com-templates-api-openapi.yml
- filename: beyourcover-com-wraps-api-openapi.yml
  format: yaml
  label: BeYourCover Wraps API
  slug: beyourcover-com-wraps-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/beyourcover-com/openapi/beyourcover-com-wraps-api-openapi.yml
claim_count: 3
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: You may not use the service to violate law, infringe intellectual property or privacy rights, generate or distribute unlawful or harmful content, evade safety controls, scrape or reverse engineer the service except where prohibited by law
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
    content_signals: true
    llms_txt_url: https://beyourcover.com/llms.txt
    x-probed: https://beyourcover.com
  train_ai:
    stance: prohibited
    text: We do not use your inputs, prompts, uploaded images, book details, or generated outputs to train AI or machine-learning models, and we do not sell them.
  train_genai:
    stance: prohibited
    text: We do not use your inputs, prompts, uploaded images, book details, or generated outputs to train AI or machine-learning models, and we do not sell them.
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: BeYourCover
provenance_date: '2026-11-09'
provider_name: BeYourCover
provider_slug: beyourcover-com
slug: beyourcover-com-ai-preferences
source_date: '2026-11-09'
source_filename: beyourcover-com-ai-preferences.yml
source_heading: AI Preferences
source_page: https://beyourcover.com/tos
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: BeYourCover\naid: beyourcover-com\nurl: https://beyourcover.com/tos\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: We do not use your inputs, prompts, uploaded images, book details, or generated outputs to train AI or machine-learning\n    models, and we do not sell them.\ntrain_genai:\n  stance: prohibited\n  text: We do not use your inputs, prompts, uploaded images, book details, or generated outputs to train AI or machine-learning\n    models, and we do not sell them.\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n \
  \ stance: prohibited\n  text: You may not use the service to violate law, infringe intellectual property or privacy rights, generate or\n    distribute unlawful or harmful content, evade safety controls, scrape or reverse engineer the service except\n    where prohibited by law\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: true\n  ai_txt_url: null\n  llms_txt_url: https://beyourcover.com/llms.txt\n  x-probed: https://beyourcover.com\n"
source_yaml_url: https://artifacts.apis.io/beyourcover-com/ai-preferences/beyourcover-com-ai-preferences.yml
stated_fields:
- train_ai
- train_genai
- agent_actions
summary_line: 3 quoted statements, read from BeYourCover's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Artificial Intelligence
- Book Cover
- Design
- Publishing
---
