---
api_specs:
- filename: usewrit-app-agent-api-openapi.yml
  format: yaml
  label: usewrit-app Agent API
  slug: usewrit-app-agent-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/usewrit-app/openapi/usewrit-app-agent-api-openapi.yml
- filename: usewrit-app-automations-api-openapi.yml
  format: yaml
  label: usewrit-app Automations API
  slug: usewrit-app-automations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/usewrit-app/openapi/usewrit-app-automations-api-openapi.yml
- filename: usewrit-app-cloud-api-openapi.yml
  format: yaml
  label: usewrit-app Cloud API
  slug: usewrit-app-cloud-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/usewrit-app/openapi/usewrit-app-cloud-api-openapi.yml
- filename: usewrit-app-crawl-api-openapi.yml
  format: yaml
  label: usewrit-app Crawl API
  slug: usewrit-app-crawl-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/usewrit-app/openapi/usewrit-app-crawl-api-openapi.yml
- filename: usewrit-app-data-api-openapi.yml
  format: yaml
  label: usewrit-app Data API
  slug: usewrit-app-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/usewrit-app/openapi/usewrit-app-data-api-openapi.yml
- filename: usewrit-app-datasets-api-openapi.yml
  format: yaml
  label: usewrit-app Datasets API
  slug: usewrit-app-datasets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/usewrit-app/openapi/usewrit-app-datasets-api-openapi.yml
- filename: usewrit-app-extractors-api-openapi.yml
  format: yaml
  label: usewrit-app Extractors API
  slug: usewrit-app-extractors-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/usewrit-app/openapi/usewrit-app-extractors-api-openapi.yml
- filename: usewrit-app-files-api-openapi.yml
  format: yaml
  label: usewrit-app Files API
  slug: usewrit-app-files-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/usewrit-app/openapi/usewrit-app-files-api-openapi.yml
- filename: usewrit-app-keys-api-openapi.yml
  format: yaml
  label: usewrit-app Keys API
  slug: usewrit-app-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/usewrit-app/openapi/usewrit-app-keys-api-openapi.yml
- filename: usewrit-app-monitors-api-openapi.yml
  format: yaml
  label: usewrit-app Monitors API
  slug: usewrit-app-monitors-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/usewrit-app/openapi/usewrit-app-monitors-api-openapi.yml
- filename: usewrit-app-personas-api-openapi.yml
  format: yaml
  label: usewrit-app Personas API
  slug: usewrit-app-personas-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/usewrit-app/openapi/usewrit-app-personas-api-openapi.yml
- filename: usewrit-app-runs-api-openapi.yml
  format: yaml
  label: usewrit-app Runs API
  slug: usewrit-app-runs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/usewrit-app/openapi/usewrit-app-runs-api-openapi.yml
- filename: usewrit-app-secrets-api-openapi.yml
  format: yaml
  label: usewrit-app Secrets API
  slug: usewrit-app-secrets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/usewrit-app/openapi/usewrit-app-secrets-api-openapi.yml
- filename: usewrit-app-selectors-api-openapi.yml
  format: yaml
  label: usewrit-app Selectors API
  slug: usewrit-app-selectors-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/usewrit-app/openapi/usewrit-app-selectors-api-openapi.yml
- filename: usewrit-app-vault-api-openapi.yml
  format: yaml
  label: usewrit-app Vault API
  slug: usewrit-app-vault-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/usewrit-app/openapi/usewrit-app-vault-api-openapi.yml
- filename: usewrit-app-workflows-api-openapi.yml
  format: yaml
  label: usewrit-app Workflows API
  slug: usewrit-app-workflows-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/usewrit-app/openapi/usewrit-app-workflows-api-openapi.yml
- filename: usewrit-app-ws-ticket-api-openapi.yml
  format: yaml
  label: usewrit-app Ws Ticket API
  slug: usewrit-app-ws-ticket-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/usewrit-app/openapi/usewrit-app-ws-ticket-api-openapi.yml
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: conditional
    text: Writ automates work a person could do in a browser, on sites you are authorized to use, with your own credentials and data.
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
    content_signals: true
    llms_txt_url: https://usewrit.app/llms.txt
    x-probed: https://usewrit.app
  train_ai:
    stance: prohibited
    text: We do not sell it or train models on your runs.
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: usewrit-app
provenance_date: '2026-11-10'
provider_name: usewrit-app
provider_slug: usewrit-app
slug: usewrit-app-ai-preferences
source_date: '2026-11-10'
source_filename: usewrit-app-ai-preferences.yml
source_heading: AI Preferences
source_page: https://usewrit.app/terms/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: usewrit-app\naid: usewrit-app\nurl: https://usewrit.app/terms/\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: We do not sell it or train models on your runs.\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: conditional\n  text: Writ automates work a person could do in a browser, on sites you are authorized to use, with your own credentials\n    and data.\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: true\n\
  \  ai_txt_url: null\n  llms_txt_url: https://usewrit.app/llms.txt\n  x-probed: https://usewrit.app\n"
source_yaml_url: https://artifacts.apis.io/usewrit-app/ai-preferences/usewrit-app-ai-preferences.yml
stated_fields:
- train_ai
- agent_actions
summary_line: 2 quoted statements, read from usewrit-app's own page on 2026-11-10.
synthetic: false
tags:
- Automation
- MCP
- No-Code
- Software-as-a-Service
---
