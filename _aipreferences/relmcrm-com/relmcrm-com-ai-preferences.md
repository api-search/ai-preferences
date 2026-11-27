---
api_specs:
- filename: relmcrm-com-activities-api-openapi.yml
  format: yaml
  label: Relm Activities API
  slug: relmcrm-com-activities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/relmcrm-com/openapi/relmcrm-com-activities-api-openapi.yml
- filename: relmcrm-com-automations-api-openapi.yml
  format: yaml
  label: Relm Automations API
  slug: relmcrm-com-automations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/relmcrm-com/openapi/relmcrm-com-automations-api-openapi.yml
- filename: relmcrm-com-batch-api-openapi.yml
  format: yaml
  label: Relm Batch API
  slug: relmcrm-com-batch-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/relmcrm-com/openapi/relmcrm-com-batch-api-openapi.yml
- filename: relmcrm-com-companies-api-openapi.yml
  format: yaml
  label: Relm Companies API
  slug: relmcrm-com-companies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/relmcrm-com/openapi/relmcrm-com-companies-api-openapi.yml
- filename: relmcrm-com-connections-api-openapi.yml
  format: yaml
  label: Relm Connections API
  slug: relmcrm-com-connections-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/relmcrm-com/openapi/relmcrm-com-connections-api-openapi.yml
- filename: relmcrm-com-contacts-api-openapi.yml
  format: yaml
  label: Relm Contacts API
  slug: relmcrm-com-contacts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/relmcrm-com/openapi/relmcrm-com-contacts-api-openapi.yml
- filename: relmcrm-com-deals-api-openapi.yml
  format: yaml
  label: Relm Deals API
  slug: relmcrm-com-deals-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/relmcrm-com/openapi/relmcrm-com-deals-api-openapi.yml
- filename: relmcrm-com-discovery-api-openapi.yml
  format: yaml
  label: Relm Discovery API
  slug: relmcrm-com-discovery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/relmcrm-com/openapi/relmcrm-com-discovery-api-openapi.yml
- filename: relmcrm-com-pipelines-api-openapi.yml
  format: yaml
  label: Relm Pipelines API
  slug: relmcrm-com-pipelines-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/relmcrm-com/openapi/relmcrm-com-pipelines-api-openapi.yml
- filename: relmcrm-com-registry-api-openapi.yml
  format: yaml
  label: Relm Registry API
  slug: relmcrm-com-registry-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/relmcrm-com/openapi/relmcrm-com-registry-api-openapi.yml
- filename: relmcrm-com-search-api-openapi.yml
  format: yaml
  label: Relm Search API
  slug: relmcrm-com-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/relmcrm-com/openapi/relmcrm-com-search-api-openapi.yml
- filename: relmcrm-com-sequences-api-openapi.yml
  format: yaml
  label: Relm Sequences API
  slug: relmcrm-com-sequences-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/relmcrm-com/openapi/relmcrm-com-sequences-api-openapi.yml
- filename: relmcrm-com-templates-api-openapi.yml
  format: yaml
  label: Relm Templates API
  slug: relmcrm-com-templates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/relmcrm-com/openapi/relmcrm-com-templates-api-openapi.yml
- filename: relmcrm-com-webhooks-api-openapi.yml
  format: yaml
  label: Relm Webhooks API
  slug: relmcrm-com-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/relmcrm-com/openapi/relmcrm-com-webhooks-api-openapi.yml
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: allowed
    text: It is designed to be operated by AI agents acting on your behalf.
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
    llms_txt_url: https://relmcrm.com/llms.txt
    x-probed: https://relmcrm.com
  train_ai:
    stance: prohibited
    text: We do not train AI models on your data, and we do not sell it or share it for advertising.
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Relm
provenance_date: '2026-11-10'
provider_name: Relm
provider_slug: relmcrm-com
slug: relmcrm-com-ai-preferences
source_date: '2026-11-10'
source_filename: relmcrm-com-ai-preferences.yml
source_heading: AI Preferences
source_page: https://relmcrm.com/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Relm\naid: relmcrm-com\nurl: https://relmcrm.com/terms\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: We do not train AI models on your data, and we do not sell it or share it for advertising.\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: allowed\n  text: It is designed to be operated by AI agents acting on your behalf.\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url:\
  \ https://relmcrm.com/llms.txt\n  x-probed: https://relmcrm.com\n"
source_yaml_url: https://artifacts.apis.io/relmcrm-com/ai-preferences/relmcrm-com-ai-preferences.yml
stated_fields:
- train_ai
- agent_actions
summary_line: 2 quoted statements, read from Relm's own page on 2026-11-10.
synthetic: false
tags:
- CRM
- Sales
- Contacts
- Deals
- Sales Pipeline
- Automation
- Webhook
- MCP
- A2A
- AI Agents
- Agent-Native
- United Arab Emirates
---
