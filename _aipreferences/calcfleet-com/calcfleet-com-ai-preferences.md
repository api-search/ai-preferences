---
api_specs:
- filename: calcfleet-com-ai-api-openapi.yml
  format: yaml
  label: CalcFleet AI API
  slug: calcfleet-com-ai-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/calcfleet-com/openapi/calcfleet-com-ai-api-openapi.yml
- filename: calcfleet-com-auto-api-openapi.yml
  format: yaml
  label: CalcFleet Auto API
  slug: calcfleet-com-auto-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/calcfleet-com/openapi/calcfleet-com-auto-api-openapi.yml
- filename: calcfleet-com-business-api-openapi.yml
  format: yaml
  label: CalcFleet Business API
  slug: calcfleet-com-business-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/calcfleet-com/openapi/calcfleet-com-business-api-openapi.yml
- filename: calcfleet-com-cooking-api-openapi.yml
  format: yaml
  label: CalcFleet Cooking API
  slug: calcfleet-com-cooking-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/calcfleet-com/openapi/calcfleet-com-cooking-api-openapi.yml
- filename: calcfleet-com-debt-api-openapi.yml
  format: yaml
  label: CalcFleet Debt API
  slug: calcfleet-com-debt-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/calcfleet-com/openapi/calcfleet-com-debt-api-openapi.yml
- filename: calcfleet-com-fitness-api-openapi.yml
  format: yaml
  label: CalcFleet Fitness API
  slug: calcfleet-com-fitness-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/calcfleet-com/openapi/calcfleet-com-fitness-api-openapi.yml
- filename: calcfleet-com-freelance-api-openapi.yml
  format: yaml
  label: CalcFleet Freelance API
  slug: calcfleet-com-freelance-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/calcfleet-com/openapi/calcfleet-com-freelance-api-openapi.yml
- filename: calcfleet-com-home-api-openapi.yml
  format: yaml
  label: CalcFleet Home API
  slug: calcfleet-com-home-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/calcfleet-com/openapi/calcfleet-com-home-api-openapi.yml
- filename: calcfleet-com-loans-api-openapi.yml
  format: yaml
  label: CalcFleet Loans API
  slug: calcfleet-com-loans-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/calcfleet-com/openapi/calcfleet-com-loans-api-openapi.yml
- filename: calcfleet-com-mortgage-api-openapi.yml
  format: yaml
  label: CalcFleet Mortgage API
  slug: calcfleet-com-mortgage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/calcfleet-com/openapi/calcfleet-com-mortgage-api-openapi.yml
- filename: calcfleet-com-pet-api-openapi.yml
  format: yaml
  label: CalcFleet Pet API
  slug: calcfleet-com-pet-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/calcfleet-com/openapi/calcfleet-com-pet-api-openapi.yml
- filename: calcfleet-com-photography-api-openapi.yml
  format: yaml
  label: CalcFleet Photography API
  slug: calcfleet-com-photography-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/calcfleet-com/openapi/calcfleet-com-photography-api-openapi.yml
- filename: calcfleet-com-pro-api-openapi.yml
  format: yaml
  label: CalcFleet Pro API
  slug: calcfleet-com-pro-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/calcfleet-com/openapi/calcfleet-com-pro-api-openapi.yml
- filename: calcfleet-com-salary-api-openapi.yml
  format: yaml
  label: CalcFleet Salary API
  slug: calcfleet-com-salary-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/calcfleet-com/openapi/calcfleet-com-salary-api-openapi.yml
- filename: calcfleet-com-savings-api-openapi.yml
  format: yaml
  label: CalcFleet Savings API
  slug: calcfleet-com-savings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/calcfleet-com/openapi/calcfleet-com-savings-api-openapi.yml
- filename: calcfleet-com-sport-api-openapi.yml
  format: yaml
  label: CalcFleet Sport API
  slug: calcfleet-com-sport-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/calcfleet-com/openapi/calcfleet-com-sport-api-openapi.yml
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: no scraping or bulk extraction beyond what your plan permits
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
    llms_txt_url: https://calcfleet.com/llms.txt
    x-probed: https://calcfleet.com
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
name: CalcFleet
provenance_date: '2026-11-09'
provider_name: CalcFleet
provider_slug: calcfleet-com
slug: calcfleet-com-ai-preferences
source_date: '2026-11-09'
source_filename: calcfleet-com-ai-preferences.yml
source_heading: AI Preferences
source_page: https://calcfleet.com/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: CalcFleet\naid: calcfleet-com\nurl: https://calcfleet.com/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: no scraping or bulk extraction beyond what your plan permits\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://calcfleet.com/llms.txt\n  x-probed: https://calcfleet.com\n"
source_yaml_url: https://artifacts.apis.io/calcfleet-com/ai-preferences/calcfleet-com-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from CalcFleet's own page on 2026-11-09.
synthetic: false
tags:
- Calculator
- Artificial Intelligence
- VCC
- Free
---
