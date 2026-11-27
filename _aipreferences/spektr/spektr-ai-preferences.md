---
api_specs:
- filename: spektr-action-api-api-openapi.yml
  format: yaml
  label: Spektr Action API
  slug: spektr-action-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spektr/openapi/spektr-action-api-api-openapi.yml
- filename: spektr-events-api-api-openapi.yml
  format: yaml
  label: Spektr Events API
  slug: spektr-events-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spektr/openapi/spektr-events-api-api-openapi.yml
- filename: spektr-execution-api-api-openapi.yml
  format: yaml
  label: Spektr Execution API
  slug: spektr-execution-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spektr/openapi/spektr-execution-api-api-openapi.yml
- filename: spektr-import-api-api-openapi.yml
  format: yaml
  label: Spektr Import API
  slug: spektr-import-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spektr/openapi/spektr-import-api-api-openapi.yml
- filename: spektr-orchestration-api-api-openapi.yml
  format: yaml
  label: Spektr Orchestration API
  slug: spektr-orchestration-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spektr/openapi/spektr-orchestration-api-api-openapi.yml
- filename: spektr-records-api-api-openapi.yml
  format: yaml
  label: Spektr Records API
  slug: spektr-records-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spektr/openapi/spektr-records-api-api-openapi.yml
- filename: spektr-transaction-definitions-api-openapi.yml
  format: yaml
  label: Spektr Transaction Definitions API
  slug: spektr-transaction-definitions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spektr/openapi/spektr-transaction-definitions-api-openapi.yml
- filename: spektr-transactions-api-openapi.yml
  format: yaml
  label: Spektr Transactions API
  slug: spektr-transactions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spektr/openapi/spektr-transactions-api-openapi.yml
- filename: spektr-workspace-fields-api-api-openapi.yml
  format: yaml
  label: Spektr Workspace Fields API
  slug: spektr-workspace-fields-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spektr/openapi/spektr-workspace-fields-api-api-openapi.yml
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: you will not access the Services through automated or non-human means, whether through a bot, script or otherwise
  agent_onboarding:
    stance: prohibited
    text: creating user accounts by automated means or under false pretenses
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
    x-probed: https://spektr.com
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
name: Spektr
provenance_date: '2026-11-10'
provider_name: Spektr
provider_slug: spektr
slug: spektr-ai-preferences
source_date: '2026-11-10'
source_filename: spektr-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.spektr.com/terms-of-service
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Spektr\naid: spektr\nurl: https://www.spektr.com/terms-of-service\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: prohibited\n  text: creating user accounts by automated means or under false pretenses\nagent_actions:\n  stance: prohibited\n  text: you will not access the Services through automated or non-human means, whether through a bot, script or\n    otherwise\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals:\
  \ false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://spektr.com\n"
source_yaml_url: https://artifacts.apis.io/spektr/ai-preferences/spektr-ai-preferences.yml
stated_fields:
- agent_onboarding
- agent_actions
summary_line: 2 quoted statements, read from Spektr's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Compliance
- RegTech
- KYB
- KYC
- Onboarding
- Transaction Monitoring
- Financial Services
- Artificial Intelligence
- Enterprise
---
