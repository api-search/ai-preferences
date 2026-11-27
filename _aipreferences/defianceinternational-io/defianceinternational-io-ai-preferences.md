---
api_specs:
- filename: defianceinternational-io-catalog-api-openapi.yml
  format: yaml
  label: Defiance International Catalog API
  slug: defianceinternational-io-catalog-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/defianceinternational-io/openapi/defianceinternational-io-catalog-api-openapi.yml
- filename: defianceinternational-io-content-api-openapi.yml
  format: yaml
  label: Defiance International Content API
  slug: defianceinternational-io-content-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/defianceinternational-io/openapi/defianceinternational-io-content-api-openapi.yml
- filename: defianceinternational-io-documents-api-openapi.yml
  format: yaml
  label: Defiance International Documents API
  slug: defianceinternational-io-documents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/defianceinternational-io/openapi/defianceinternational-io-documents-api-openapi.yml
- filename: defianceinternational-io-machine-documents-api-openapi.yml
  format: yaml
  label: Defiance International Machine Documents API
  slug: defianceinternational-io-machine-documents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/defianceinternational-io/openapi/defianceinternational-io-machine-documents-api-openapi.yml
- filename: defianceinternational-io-platform-api-openapi.yml
  format: yaml
  label: Defiance International Platform API
  slug: defianceinternational-io-platform-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/defianceinternational-io/openapi/defianceinternational-io-platform-api-openapi.yml
- filename: defianceinternational-io-research-register-api-openapi.yml
  format: yaml
  label: Defiance International Research Register API
  slug: defianceinternational-io-research-register-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/defianceinternational-io/openapi/defianceinternational-io-research-register-api-openapi.yml
- filename: defianceinternational-io-studies-api-openapi.yml
  format: yaml
  label: Defiance International Studies API
  slug: defianceinternational-io-studies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/defianceinternational-io/openapi/defianceinternational-io-studies-api-openapi.yml
claim_count: 4
description: ''
doc:
  agent_actions:
    stance: conditional
    text: Software and AI agents must act for an identified Buyer with actual authority.
  agent_onboarding:
    stance: conditional
    text: Automated orders may use only supported purchasing interfaces and must satisfy the same eligibility, order confirmation and assent requirements as other orders.
  agent_purchases:
    stance: conditional
    text: Permission to read public data does not authorize a purchase, payment, account change or acceptance of an agreement on another person's behalf.
  ai_use:
    stance: unstated
    text: null
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: https://defianceinternational.io/llms.txt
    x-probed: https://defianceinternational.io
  train_ai:
    stance: conditional
    text: use of protected content to train a general-purpose model requires a separate license unless applicable law independently permits the activity.
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Defiance International
provenance_date: '2026-11-09'
provider_name: Defiance International
provider_slug: defianceinternational-io
slug: defianceinternational-io-ai-preferences
source_date: '2026-11-09'
source_filename: defianceinternational-io-ai-preferences.yml
source_heading: AI Preferences
source_page: https://defianceinternational.io/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Defiance International\naid: defianceinternational-io\nurl: https://defianceinternational.io/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\n  truncated: true\ntrain_ai:\n  stance: conditional\n  text: use of protected content to train a general-purpose model requires a separate license unless applicable\n    law independently permits the activity.\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: conditional\n  text: Automated orders may use only supported purchasing interfaces and must satisfy the same eligibility, order\n    confirmation and assent\
  \ requirements as other orders.\nagent_actions:\n  stance: conditional\n  text: Software and AI agents must act for an identified Buyer with actual authority.\nagent_purchases:\n  stance: conditional\n  text: Permission to read public data does not authorize a purchase, payment, account change or acceptance of an\n    agreement on another person's behalf.\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://defianceinternational.io/llms.txt\n  x-probed: https://defianceinternational.io\n"
source_yaml_url: https://artifacts.apis.io/defianceinternational-io/ai-preferences/defianceinternational-io-ai-preferences.yml
stated_fields:
- train_ai
- agent_onboarding
- agent_actions
- agent_purchases
summary_line: 4 quoted statements, read from Defiance International's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Research Chemicals
- Peptides
- Certificate of Analysis
- Laboratory Supplies
- E-Commerce
- MCP
---
