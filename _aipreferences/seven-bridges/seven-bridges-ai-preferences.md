---
api_specs:
- filename: seven-bridges-action-api-openapi.yml
  format: yaml
  label: Seven Bridges Action API
  slug: seven-bridges-action-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/seven-bridges/openapi/seven-bridges-action-api-openapi.yml
- filename: seven-bridges-api-settings-api-openapi.yml
  format: yaml
  label: Seven Bridges API Settings API
  slug: seven-bridges-api-settings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/seven-bridges/openapi/seven-bridges-api-settings-api-openapi.yml
- filename: seven-bridges-apps-api-openapi.yml
  format: yaml
  label: Seven Bridges Apps API
  slug: seven-bridges-apps-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/seven-bridges/openapi/seven-bridges-apps-api-openapi.yml
- filename: seven-bridges-billing-api-openapi.yml
  format: yaml
  label: Seven Bridges Billing API
  slug: seven-bridges-billing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/seven-bridges/openapi/seven-bridges-billing-api-openapi.yml
- filename: seven-bridges-bulk-api-openapi.yml
  format: yaml
  label: Seven Bridges Bulk API
  slug: seven-bridges-bulk-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/seven-bridges/openapi/seven-bridges-bulk-api-openapi.yml
- filename: seven-bridges-files-api-openapi.yml
  format: yaml
  label: Seven Bridges Files API
  slug: seven-bridges-files-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/seven-bridges/openapi/seven-bridges-files-api-openapi.yml
- filename: seven-bridges-https-api-openapi.yml
  format: yaml
  label: 'Seven Bridges Https: API'
  slug: seven-bridges-https-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/seven-bridges/openapi/seven-bridges-https-api-openapi.yml
- filename: seven-bridges-projects-api-openapi.yml
  format: yaml
  label: Seven Bridges Projects API
  slug: seven-bridges-projects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/seven-bridges/openapi/seven-bridges-projects-api-openapi.yml
- filename: seven-bridges-rate-limit-api-openapi.yml
  format: yaml
  label: Seven Bridges Rate Limit API
  slug: seven-bridges-rate-limit-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/seven-bridges/openapi/seven-bridges-rate-limit-api-openapi.yml
- filename: seven-bridges-search-api-openapi.yml
  format: yaml
  label: Seven Bridges Search API
  slug: seven-bridges-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/seven-bridges/openapi/seven-bridges-search-api-openapi.yml
- filename: seven-bridges-seven-bridges-platform-api-openapi.yml
  format: yaml
  label: Seven Bridges Seven Bridges Platform API
  slug: seven-bridges-seven-bridges-platform-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/seven-bridges/openapi/seven-bridges-seven-bridges-platform-api-openapi.yml
- filename: seven-bridges-storage-api-openapi.yml
  format: yaml
  label: Seven Bridges Storage API
  slug: seven-bridges-storage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/seven-bridges/openapi/seven-bridges-storage-api-openapi.yml
- filename: seven-bridges-tasks-api-openapi.yml
  format: yaml
  label: Seven Bridges Tasks API
  slug: seven-bridges-tasks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/seven-bridges/openapi/seven-bridges-tasks-api-openapi.yml
- filename: seven-bridges-upload-api-openapi.yml
  format: yaml
  label: Seven Bridges Upload API
  slug: seven-bridges-upload-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/seven-bridges/openapi/seven-bridges-upload-api-openapi.yml
- filename: seven-bridges-user-api-openapi.yml
  format: yaml
  label: Seven Bridges User API
  slug: seven-bridges-user-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/seven-bridges/openapi/seven-bridges-user-api-openapi.yml
- filename: seven-bridges-users-api-openapi.yml
  format: yaml
  label: Seven Bridges Users API
  slug: seven-bridges-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/seven-bridges/openapi/seven-bridges-users-api-openapi.yml
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: Utilize any automated means, including without limitation scraping, to obtain content from the Services, with the exception of authorized use of the Seven Bridges API.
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
    x-probed: https://www.sevenbridges.com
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
name: Seven Bridges
provenance_date: '2026-11-10'
provider_name: Seven Bridges
provider_slug: seven-bridges
slug: seven-bridges-ai-preferences
source_date: '2026-11-10'
source_filename: seven-bridges-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.sevenbridges.com/terms-of-service/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Seven Bridges\naid: seven-bridges\nurl: https://www.sevenbridges.com/terms-of-service/\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: Utilize any automated means, including without limitation scraping, to obtain content from the Services,\n    with the exception of authorized use of the Seven Bridges API.\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals:\
  \ false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://www.sevenbridges.com\n"
source_yaml_url: https://artifacts.apis.io/seven-bridges/ai-preferences/seven-bridges-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from Seven Bridges's own page on 2026-11-10.
synthetic: false
tags:
- Genomics
- Bioinformatics
- Life Sciences
- Healthcare
- Cloud Computing
- Data Analysis
- Workflow Automation
- Research
- Precision Medicine
- Common Workflow Language
- File Storage
- Company
---
