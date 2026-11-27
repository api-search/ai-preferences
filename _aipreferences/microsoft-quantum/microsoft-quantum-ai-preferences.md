---
api_specs:
- filename: microsoft-quantum-offerings-api-openapi.yml
  format: yaml
  label: Microsoft Azure Quantum Offerings API
  slug: microsoft-quantum-offerings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/microsoft-quantum/openapi/microsoft-quantum-offerings-api-openapi.yml
- filename: microsoft-quantum-operations-api-openapi.yml
  format: yaml
  label: Microsoft Azure Quantum Operations API
  slug: microsoft-quantum-operations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/microsoft-quantum/openapi/microsoft-quantum-operations-api-openapi.yml
- filename: microsoft-quantum-subscriptions-api-openapi.yml
  format: yaml
  label: Microsoft Azure Quantum Subscriptions API
  slug: microsoft-quantum-subscriptions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/microsoft-quantum/openapi/microsoft-quantum-subscriptions-api-openapi.yml
- filename: microsoft-quantum-suiteoffers-api-openapi.yml
  format: yaml
  label: Microsoft Azure Quantum SuiteOffers API
  slug: microsoft-quantum-suiteoffers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/microsoft-quantum/openapi/microsoft-quantum-suiteoffers-api-openapi.yml
- filename: microsoft-quantum-workspaces-api-openapi.yml
  format: yaml
  label: Microsoft Azure Quantum Workspaces API
  slug: microsoft-quantum-workspaces-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/microsoft-quantum/openapi/microsoft-quantum-workspaces-api-openapi.yml
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: You may not use web scraping, web harvesting, or web data extraction methods to extract data from the AI services.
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
    x-probed: https://www.microsoft.com
  train_ai:
    stance: prohibited
    text: You may not use the AI services, or data from the AI services, to create, train, or improve (directly or indirectly) any other AI service.
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Microsoft Azure Quantum
provenance_date: '2026-11-10'
provider_name: Microsoft Azure Quantum
provider_slug: microsoft-quantum
slug: microsoft-quantum-ai-preferences
source_date: '2026-11-10'
source_filename: microsoft-quantum-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.microsoft.com/en-us/legal/terms-of-use
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Microsoft Azure Quantum\naid: microsoft-quantum\nurl: https://www.microsoft.com/en-us/legal/terms-of-use\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: You may not use the AI services, or data from the AI services, to create, train, or improve (directly or\n    indirectly) any other AI service.\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: You may not use web scraping, web harvesting, or web data extraction methods to extract data from the AI\n\
  \    services.\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://www.microsoft.com\n"
source_yaml_url: https://artifacts.apis.io/microsoft-quantum/ai-preferences/microsoft-quantum-ai-preferences.yml
stated_fields:
- train_ai
- agent_actions
summary_line: 2 quoted statements, read from Microsoft Azure Quantum's own page on 2026-11-10.
synthetic: false
tags:
- Quantum
- Quantum Computing
- Microsoft Azure
- Microsoft
- Q#
- QDK
- Resource Estimation
- IonQ
- Quantinuum
- Pasqal
- Rigetti
- Hybrid Quantum
- Fault Tolerance
---
