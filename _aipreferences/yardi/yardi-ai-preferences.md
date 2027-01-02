---
api_specs:
- filename: yardi-billing-and-payments-api-openapi.yml
  format: yaml
  label: Yardi Billing and Payments Interface
  slug: yardi-billing-and-payments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/yardi/openapi/yardi-billing-and-payments-api-openapi.yml
- filename: yardi-common-data-api-openapi.yml
  format: yaml
  label: Yardi Common Data Interface
  slug: yardi-common-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/yardi/openapi/yardi-common-data-api-openapi.yml
- filename: yardi-job-cost-api-openapi.yml
  format: yaml
  label: Yardi Job Cost Interface
  slug: yardi-job-cost-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/yardi/openapi/yardi-job-cost-api-openapi.yml
- filename: yardi-service-requests-api-openapi.yml
  format: yaml
  label: Yardi Service Requests Interface
  slug: yardi-service-requests-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/yardi/openapi/yardi-service-requests-api-openapi.yml
- filename: yardi-vendor-invoicing-api-openapi.yml
  format: yaml
  label: Yardi Vendor Invoicing Interface
  slug: yardi-vendor-invoicing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/yardi/openapi/yardi-vendor-invoicing-api-openapi.yml
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: Company shall not develop, use or permit the use of web automation tools that would mimic an individual’s access to or use of Data Exchange Program.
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
    aipref_header: null
    content_signals: null
    llms_txt_url: null
    x-probed: https://www.yardi.com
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
name: Yardi
provenance_date: '2026-11-10'
provider_name: Yardi
provider_slug: yardi
slug: yardi-ai-preferences
source_date: '2026-11-10'
source_filename: yardi-ai-preferences.yml
source_heading: AI Preferences
source_page: https://resources.yardi.com/legal/rc-api-tou/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Yardi\naid: yardi\nurl: https://resources.yardi.com/legal/rc-api-tou/\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: Company shall not develop, use or permit the use of web automation tools that would mimic an individual’s\n    access to or use of Data Exchange Program.\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: null\n  content_signals: null\n  ai_txt_url: null\n\
  \  llms_txt_url: null\n  x-probed: https://www.yardi.com\n"
source_yaml_url: https://artifacts.apis.io/yardi/ai-preferences/yardi-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from Yardi's own page on 2026-11-10.
synthetic: false
tags:
- Accounting
- Commercial Real Estate
- Co-Working
- Investment Management
- MCP
- Multifamily
- Property Management
- PropTech
- Real Estate
- Residential
- Self Storage
- Senior Living
- Canada
- Rentals
- Affordable Housing
- Tenancy
- Payments
- Artificial Intelligence
---
