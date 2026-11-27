---
api_specs:
- filename: sap-event-mesh-asyncapi.yml
  format: yaml
  label: SAP Event Mesh API
  slug: sap-event-mesh-api
  spec_type: AsyncAPI
  url: https://artifacts.apis.io/sap/asyncapi/sap-event-mesh-asyncapi.yml
- filename: sap-addresses-api-openapi.yml
  format: yaml
  label: SAP Addresses API
  slug: sap-addresses-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sap/openapi/sap-addresses-api-openapi.yml
- filename: sap-artifacts-api-openapi.yml
  format: yaml
  label: SAP Artifacts API
  slug: sap-artifacts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sap/openapi/sap-artifacts-api-openapi.yml
- filename: sap-authentication-api-openapi.yml
  format: yaml
  label: SAP Authentication API
  slug: sap-authentication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sap/openapi/sap-authentication-api-openapi.yml
- filename: sap-bank-accounts-api-openapi.yml
  format: yaml
  label: SAP Bank Accounts API
  slug: sap-bank-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sap/openapi/sap-bank-accounts-api-openapi.yml
- filename: sap-business-partners-api-openapi.yml
  format: yaml
  label: SAP Business Partners API
  slug: sap-business-partners-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sap/openapi/sap-business-partners-api-openapi.yml
- filename: sap-configurations-api-openapi.yml
  format: yaml
  label: SAP Configurations API
  slug: sap-configurations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sap/openapi/sap-configurations-api-openapi.yml
- filename: sap-deployments-api-openapi.yml
  format: yaml
  label: SAP Deployments API
  slug: sap-deployments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sap/openapi/sap-deployments-api-openapi.yml
- filename: sap-executions-api-openapi.yml
  format: yaml
  label: SAP Executions API
  slug: sap-executions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sap/openapi/sap-executions-api-openapi.yml
- filename: sap-invoices-api-openapi.yml
  format: yaml
  label: SAP Invoices API
  slug: sap-invoices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sap/openapi/sap-invoices-api-openapi.yml
- filename: sap-items-api-openapi.yml
  format: yaml
  label: SAP Items API
  slug: sap-items-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sap/openapi/sap-items-api-openapi.yml
- filename: sap-journal-entries-api-openapi.yml
  format: yaml
  label: SAP Journal Entries API
  slug: sap-journal-entries-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sap/openapi/sap-journal-entries-api-openapi.yml
- filename: sap-orders-api-openapi.yml
  format: yaml
  label: SAP Orders API
  slug: sap-orders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sap/openapi/sap-orders-api-openapi.yml
- filename: sap-roles-api-openapi.yml
  format: yaml
  label: SAP Roles API
  slug: sap-roles-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sap/openapi/sap-roles-api-openapi.yml
- filename: sap-scenarios-api-openapi.yml
  format: yaml
  label: SAP Scenarios API
  slug: sap-scenarios-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sap/openapi/sap-scenarios-api-openapi.yml
- filename: sap-tax-numbers-api-openapi.yml
  format: yaml
  label: SAP Tax Numbers API
  slug: sap-tax-numbers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sap/openapi/sap-tax-numbers-api-openapi.yml
claim_count: 3
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: access an SAP Website by and/or use any automated data gathering or extraction methods or similar or related technologies designed to scrape or extract data from SAP Websites
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: prohibited
    text: Cache, store or redistribute SAP Websites, SAP Materials and/or User Content or make them available to any third party, including any data broker or AI provider.
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: https://www.sap.com/llms.txt
    x-probed: https://sap.com
  train_ai:
    stance: prohibited
    text: including, but not limited, for text and data mining purposes or artificial intelligence training, improvement or evaluation
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: SAP
provenance_date: '2026-11-10'
provider_name: SAP
provider_slug: sap
slug: sap-ai-preferences
source_date: '2026-11-10'
source_filename: sap-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.sap.com/about/legal/terms-of-use.html
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: SAP\naid: sap\nurl: https://www.sap.com/about/legal/terms-of-use.html\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: including, but not limited, for text and data mining purposes or artificial intelligence training, improvement\n    or evaluation\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: prohibited\n  text: Cache, store or redistribute SAP Websites, SAP Materials and/or User Content or make them available to any\n    third party, including any data broker or AI provider.\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n\
  \  text: access an SAP Website by and/or use any automated data gathering or extraction methods or similar or related\n    technologies designed to scrape or extract data from SAP Websites\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://www.sap.com/llms.txt\n  x-probed: https://sap.com\n"
source_yaml_url: https://artifacts.apis.io/sap/ai-preferences/sap-ai-preferences.yml
stated_fields:
- train_ai
- ai_use
- agent_actions
summary_line: 3 quoted statements, read from SAP's own page on 2026-11-10.
synthetic: false
tags:
- SAP
- Artificial Intelligence
- BTP
- Business Applications
- Cloud
- Data Management
- Enterprise
- ERP
- Integration
- Real-Time
- A2A
---
