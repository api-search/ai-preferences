---
api_specs:
- filename: amazon-service-catalog-portfolios-api-openapi.yml
  format: yaml
  label: Amazon Service Catalog Portfolios API
  slug: amazon-service-catalog-portfolios-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-service-catalog/openapi/amazon-service-catalog-portfolios-api-openapi.yml
- filename: amazon-service-catalog-products-api-openapi.yml
  format: yaml
  label: Amazon Service Catalog Products API
  slug: amazon-service-catalog-products-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-service-catalog/openapi/amazon-service-catalog-products-api-openapi.yml
- filename: amazon-service-catalog-provisioned-products-api-openapi.yml
  format: yaml
  label: Amazon Service Catalog Provisioned Products API
  slug: amazon-service-catalog-provisioned-products-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-service-catalog/openapi/amazon-service-catalog-provisioned-products-api-openapi.yml
- filename: amazon-service-catalog-budget-api-openapi.yml
  format: yaml
  label: Amazon Service Catalog Service Catalog Budget API
  slug: amazon-service-catalog-budget-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-service-catalog/openapi/amazon-service-catalog-budget-api-openapi.yml
- filename: amazon-service-catalog-constraint-api-openapi.yml
  format: yaml
  label: Amazon Service Catalog Service Catalog Constraint API
  slug: amazon-service-catalog-constraint-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-service-catalog/openapi/amazon-service-catalog-constraint-api-openapi.yml
- filename: amazon-service-catalog-operations-api-openapi.yml
  format: yaml
  label: Amazon Service Catalog Service Catalog Operations API
  slug: amazon-service-catalog-operations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-service-catalog/openapi/amazon-service-catalog-operations-api-openapi.yml
- filename: amazon-service-catalog-portfolio-share-api-openapi.yml
  format: yaml
  label: Amazon Service Catalog Service Catalog Portfolio Share API
  slug: amazon-service-catalog-portfolio-share-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-service-catalog/openapi/amazon-service-catalog-portfolio-share-api-openapi.yml
- filename: amazon-service-catalog-principal-api-openapi.yml
  format: yaml
  label: Amazon Service Catalog Service Catalog Principal API
  slug: amazon-service-catalog-principal-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-service-catalog/openapi/amazon-service-catalog-principal-api-openapi.yml
- filename: amazon-service-catalog-provisioned-product-plan-api-openapi.yml
  format: yaml
  label: Amazon Service Catalog Service Catalog Provisioned Product Plan API
  slug: amazon-service-catalog-provisioned-product-plan-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-service-catalog/openapi/amazon-service-catalog-provisioned-product-plan-api-openapi.yml
- filename: amazon-service-catalog-provisioning-artifact-api-openapi.yml
  format: yaml
  label: Amazon Service Catalog Service Catalog Provisioning Artifact API
  slug: amazon-service-catalog-provisioning-artifact-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-service-catalog/openapi/amazon-service-catalog-provisioning-artifact-api-openapi.yml
- filename: amazon-service-catalog-service-action-api-openapi.yml
  format: yaml
  label: Amazon Service Catalog Service Catalog Service Action API
  slug: amazon-service-catalog-service-action-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-service-catalog/openapi/amazon-service-catalog-service-action-api-openapi.yml
- filename: amazon-service-catalog-tag-option-api-openapi.yml
  format: yaml
  label: Amazon Service Catalog Service Catalog Tag Option API
  slug: amazon-service-catalog-tag-option-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-service-catalog/openapi/amazon-service-catalog-tag-option-api-openapi.yml
- filename: amazon-service-catalog-applications-api-openapi.yml
  format: yaml
  label: Amazon Service Catalog Service Catalog Applications API
  slug: amazon-service-catalog-applications-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-service-catalog/openapi/amazon-service-catalog-applications-api-openapi.yml
- filename: amazon-service-catalog-attribute-groups-api-openapi.yml
  format: yaml
  label: Amazon Service Catalog Service Catalog Attribute Groups API
  slug: amazon-service-catalog-attribute-groups-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-service-catalog/openapi/amazon-service-catalog-attribute-groups-api-openapi.yml
- filename: amazon-service-catalog-resources-api-openapi.yml
  format: yaml
  label: Amazon Service Catalog Service Catalog Resources API
  slug: amazon-service-catalog-resources-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-service-catalog/openapi/amazon-service-catalog-resources-api-openapi.yml
- filename: amazon-service-catalog-tags-api-openapi.yml
  format: yaml
  label: Amazon Service Catalog Service Catalog Tags API
  slug: amazon-service-catalog-tags-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-service-catalog/openapi/amazon-service-catalog-tags-api-openapi.yml
claim_count: 2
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
    stance: allowed
    text: To improve performance, such services may use cross-region inference, using the optimal AWS Region to process your Content when running model inference.
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: null
    x-probed: https://aws.amazon.com
  train_ai:
    stance: conditional
    text: You may instruct AWS not to use and store your Amazon CloudWatch ML Content as described in the prior sentence by configuring an AI services opt-out policy using AWS Organizations.
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Amazon Service Catalog
provenance_date: '2026-11-09'
provider_name: Amazon Service Catalog
provider_slug: amazon-service-catalog
slug: amazon-service-catalog-ai-preferences
source_date: '2026-11-09'
source_filename: amazon-service-catalog-ai-preferences.yml
source_heading: AI Preferences
source_page: https://aws.amazon.com/service-terms/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Amazon Service Catalog\naid: amazon-service-catalog\nurl: https://aws.amazon.com/service-terms/\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\n  truncated: true\ntrain_ai:\n  stance: conditional\n  text: You may instruct AWS not to use and store your Amazon CloudWatch ML Content as described in the prior sentence\n    by configuring an AI services opt-out policy using AWS Organizations.\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: allowed\n  text: To improve performance, such services may use cross-region inference, using the optimal AWS Region to process\n    your Content when running model inference.\n\
  agent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: unstated\n  text: null\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://aws.amazon.com\n"
source_yaml_url: https://artifacts.apis.io/amazon-service-catalog/ai-preferences/amazon-service-catalog-ai-preferences.yml
stated_fields:
- train_ai
- ai_use
summary_line: 2 quoted statements, read from Amazon Service Catalog's own page on 2026-11-09.
synthetic: false
tags:
- Amazon Web Services
- Cloud Governance
- Compliance
- IT Governance
- Service Catalog
---
