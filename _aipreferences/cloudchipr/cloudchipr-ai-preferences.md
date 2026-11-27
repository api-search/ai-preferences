---
api_specs:
- filename: cloudchipr-accounts-api-openapi.yml
  format: yaml
  label: CloudChipr Accounts API
  slug: cloudchipr-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cloudchipr/openapi/cloudchipr-accounts-api-openapi.yml
- filename: cloudchipr-budgets-api-openapi.yml
  format: yaml
  label: CloudChipr Budgets API
  slug: cloudchipr-budgets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cloudchipr/openapi/cloudchipr-budgets-api-openapi.yml
- filename: cloudchipr-categories-api-openapi.yml
  format: yaml
  label: CloudChipr Categories API
  slug: cloudchipr-categories-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cloudchipr/openapi/cloudchipr-categories-api-openapi.yml
- filename: cloudchipr-custom-data-api-openapi.yml
  format: yaml
  label: CloudChipr Custom Data API
  slug: cloudchipr-custom-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cloudchipr/openapi/cloudchipr-custom-data-api-openapi.yml
- filename: cloudchipr-dashboards-api-openapi.yml
  format: yaml
  label: CloudChipr Dashboards API
  slug: cloudchipr-dashboards-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cloudchipr/openapi/cloudchipr-dashboards-api-openapi.yml
- filename: cloudchipr-filters-api-openapi.yml
  format: yaml
  label: CloudChipr Filters API
  slug: cloudchipr-filters-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cloudchipr/openapi/cloudchipr-filters-api-openapi.yml
- filename: cloudchipr-regions-api-openapi.yml
  format: yaml
  label: CloudChipr Regions API
  slug: cloudchipr-regions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cloudchipr/openapi/cloudchipr-regions-api-openapi.yml
- filename: cloudchipr-resource-explorer-api-openapi.yml
  format: yaml
  label: CloudChipr Resource Explorer API
  slug: cloudchipr-resource-explorer-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cloudchipr/openapi/cloudchipr-resource-explorer-api-openapi.yml
- filename: cloudchipr-resources-api-openapi.yml
  format: yaml
  label: CloudChipr Resources API
  slug: cloudchipr-resources-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cloudchipr/openapi/cloudchipr-resources-api-openapi.yml
- filename: cloudchipr-savings-opportunities-api-openapi.yml
  format: yaml
  label: CloudChipr Savings Opportunities API
  slug: cloudchipr-savings-opportunities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cloudchipr/openapi/cloudchipr-savings-opportunities-api-openapi.yml
- filename: cloudchipr-widgets-api-openapi.yml
  format: yaml
  label: CloudChipr Widgets API
  slug: cloudchipr-widgets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cloudchipr/openapi/cloudchipr-widgets-api-openapi.yml
claim_count: 3
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: Engage in any automated use of the system, such as using scripts to send comments or messages, or using any data mining, robots, or similar data gathering and extraction tools.
  agent_onboarding:
    stance: prohibited
    text: creating user accounts by automated means or under false pretenses.
  agent_purchases:
    stance: prohibited
    text: Use a buying agent or purchasing agent to make purchases on the Site.
  ai_use:
    stance: unstated
    text: null
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: https://cloudchipr.com/llms.txt
    x-probed: https://cloudchipr.com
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
name: CloudChipr
provenance_date: '2026-11-09'
provider_name: CloudChipr
provider_slug: cloudchipr
slug: cloudchipr-ai-preferences
source_date: '2026-11-09'
source_filename: cloudchipr-ai-preferences.yml
source_heading: AI Preferences
source_page: https://cloudchipr.com/terms-conditions
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: CloudChipr\naid: cloudchipr\nurl: https://cloudchipr.com/terms-conditions\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\n  truncated: true\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: prohibited\n  text: creating user accounts by automated means or under false pretenses.\nagent_actions:\n  stance: prohibited\n  text: Engage in any automated use of the system, such as using scripts to send comments or messages, or using\n    any data mining, robots, or similar data gathering and extraction tools.\nagent_purchases:\n\
  \  stance: prohibited\n  text: Use a buying agent or purchasing agent to make purchases on the Site.\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://cloudchipr.com/llms.txt\n  x-probed: https://cloudchipr.com\n"
source_yaml_url: https://artifacts.apis.io/cloudchipr/ai-preferences/cloudchipr-ai-preferences.yml
stated_fields:
- agent_onboarding
- agent_actions
- agent_purchases
summary_line: 3 quoted statements, read from CloudChipr's own page on 2026-11-09.
synthetic: false
tags:
- Amazon Web Services
- Microsoft Azure
- Cloud Cost Management
- Cost Optimization
- FinOps
- GCP
- Multi-Cloud
- Resource Cleanup
- Rightsizing
---
