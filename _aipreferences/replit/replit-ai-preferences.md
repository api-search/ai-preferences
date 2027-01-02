---
api_specs:
- filename: replit-deployments-api-openapi.yml
  format: yaml
  label: Replit Deployments API
  slug: replit-deployments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/replit/openapi/replit-deployments-api-openapi.yml
- filename: replit-repls-api-openapi.yml
  format: yaml
  label: Replit Repls API
  slug: replit-repls-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/replit/openapi/replit-repls-api-openapi.yml
- filename: replit-users-api-openapi.yml
  format: yaml
  label: Replit Users API
  slug: replit-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/replit/openapi/replit-users-api-openapi.yml
- filename: replit-approval-requests-api-openapi.yml
  format: yaml
  label: Replit Approval requests API
  slug: replit-approval-requests-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/replit/openapi/replit-approval-requests-api-openapi.yml
- filename: replit-budgets-api-openapi.yml
  format: yaml
  label: Replit Budgets API
  slug: replit-budgets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/replit/openapi/replit-budgets-api-openapi.yml
- filename: replit-compliance-api-openapi.yml
  format: yaml
  label: Replit Compliance API
  slug: replit-compliance-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/replit/openapi/replit-compliance-api-openapi.yml
- filename: replit-groups-api-openapi.yml
  format: yaml
  label: Replit Groups API
  slug: replit-groups-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/replit/openapi/replit-groups-api-openapi.yml
- filename: replit-members-api-openapi.yml
  format: yaml
  label: Replit Members API
  slug: replit-members-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/replit/openapi/replit-members-api-openapi.yml
- filename: replit-projects-api-openapi.yml
  format: yaml
  label: Replit Projects API
  slug: replit-projects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/replit/openapi/replit-projects-api-openapi.yml
- filename: replit-usage-api-openapi.yml
  format: yaml
  label: Replit Usage API
  slug: replit-usage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/replit/openapi/replit-usage-api-openapi.yml
- filename: replit-workspaces-api-openapi.yml
  format: yaml
  label: Replit Workspaces API
  slug: replit-workspaces-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/replit/openapi/replit-workspaces-api-openapi.yml
claim_count: 3
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: Interfering with, disrupting, or creating an undue burden on the Service, including by sending excessive data or requests to the Service
  agent_onboarding:
    stance: prohibited
    text: Creating accounts with automation or registering multiple accounts.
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
    llms_txt_url: https://replit.com/llms.txt
    x-probed: https://replit.com
  train_ai:
    stance: prohibited
    text: Scraping or otherwise obtaining content, whether for training or extracting data for machine learning models
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Replit
provenance_date: '2026-11-10'
provider_name: Replit
provider_slug: replit
slug: replit-ai-preferences
source_date: '2026-11-10'
source_filename: replit-ai-preferences.yml
source_heading: AI Preferences
source_page: https://replit.com/terms-of-service
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Replit\naid: replit\nurl: https://replit.com/terms-of-service\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: Scraping or otherwise obtaining content, whether for training or extracting data for machine learning models\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: prohibited\n  text: Creating accounts with automation or registering multiple accounts.\nagent_actions:\n  stance: prohibited\n  text: Interfering with, disrupting, or creating an undue burden on the Service, including by sending excessive\n    data or\
  \ requests to the Service\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://replit.com/llms.txt\n  x-probed: https://replit.com\n"
source_yaml_url: https://artifacts.apis.io/replit/ai-preferences/replit-ai-preferences.yml
stated_fields:
- train_ai
- agent_onboarding
- agent_actions
summary_line: 3 quoted statements, read from Replit's own page on 2026-11-10.
synthetic: false
tags:
- Code
- Compiling
- Developer Tools
- Development Environment
- Programming Language
- Version Control
---
