---
api_specs:
- filename: superdocs-app-account-api-openapi.yml
  format: yaml
  label: superdocs-app Account API
  slug: superdocs-app-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/superdocs-app/openapi/superdocs-app-account-api-openapi.yml
- filename: superdocs-app-agents-api-openapi.yml
  format: yaml
  label: superdocs-app Agents API
  slug: superdocs-app-agents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/superdocs-app/openapi/superdocs-app-agents-api-openapi.yml
- filename: superdocs-app-approval-api-openapi.yml
  format: yaml
  label: superdocs-app Approval API
  slug: superdocs-app-approval-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/superdocs-app/openapi/superdocs-app-approval-api-openapi.yml
- filename: superdocs-app-attachments-api-openapi.yml
  format: yaml
  label: superdocs-app Attachments API
  slug: superdocs-app-attachments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/superdocs-app/openapi/superdocs-app-attachments-api-openapi.yml
- filename: superdocs-app-chat-api-openapi.yml
  format: yaml
  label: superdocs-app Chat API
  slug: superdocs-app-chat-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/superdocs-app/openapi/superdocs-app-chat-api-openapi.yml
- filename: superdocs-app-documents-api-openapi.yml
  format: yaml
  label: superdocs-app Documents API
  slug: superdocs-app-documents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/superdocs-app/openapi/superdocs-app-documents-api-openapi.yml
- filename: superdocs-app-downloads-api-openapi.yml
  format: yaml
  label: superdocs-app Downloads API
  slug: superdocs-app-downloads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/superdocs-app/openapi/superdocs-app-downloads-api-openapi.yml
- filename: superdocs-app-health-api-openapi.yml
  format: yaml
  label: superdocs-app Health API
  slug: superdocs-app-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/superdocs-app/openapi/superdocs-app-health-api-openapi.yml
- filename: superdocs-app-jobs-api-openapi.yml
  format: yaml
  label: superdocs-app Jobs API
  slug: superdocs-app-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/superdocs-app/openapi/superdocs-app-jobs-api-openapi.yml
- filename: superdocs-app-mcp-api-openapi.yml
  format: yaml
  label: superdocs-app MCP API
  slug: superdocs-app-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/superdocs-app/openapi/superdocs-app-mcp-api-openapi.yml
- filename: superdocs-app-promo-api-openapi.yml
  format: yaml
  label: superdocs-app Promo API
  slug: superdocs-app-promo-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/superdocs-app/openapi/superdocs-app-promo-api-openapi.yml
- filename: superdocs-app-sessions-api-openapi.yml
  format: yaml
  label: superdocs-app Sessions API
  slug: superdocs-app-sessions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/superdocs-app/openapi/superdocs-app-sessions-api-openapi.yml
- filename: superdocs-app-templates-api-openapi.yml
  format: yaml
  label: superdocs-app Templates API
  slug: superdocs-app-templates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/superdocs-app/openapi/superdocs-app-templates-api-openapi.yml
- filename: superdocs-app-typebar-api-universal-document-ai-api-openapi.yml
  format: yaml
  label: 'superdocs-app Typebar API: Universal Document AI API'
  slug: superdocs-app-typebar-api-universal-document-ai-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/superdocs-app/openapi/superdocs-app-typebar-api-universal-document-ai-api-openapi.yml
- filename: superdocs-app-uploads-api-openapi.yml
  format: yaml
  label: superdocs-app Uploads API
  slug: superdocs-app-uploads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/superdocs-app/openapi/superdocs-app-uploads-api-openapi.yml
- filename: superdocs-app-users-api-openapi.yml
  format: yaml
  label: superdocs-app Users API
  slug: superdocs-app-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/superdocs-app/openapi/superdocs-app-users-api-openapi.yml
- filename: superdocs-app-well-known-api-openapi.yml
  format: yaml
  label: superdocs-app .well Known API
  slug: superdocs-app-well-known-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/superdocs-app/openapi/superdocs-app-well-known-api-openapi.yml
claim_count: 3
description: ''
doc:
  agent_actions:
    stance: conditional
    text: Access the Service through automated means (bots, scrapers, crawlers) except through the API as permitted by your Subscription Plan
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
    llms_txt_url: https://typebar.ai/llms.txt
    x-probed: https://typebar.ai
  train_ai:
    stance: prohibited
    text: We do not use your documents, prompts, or Content to train any AI or machine learning models.
  train_genai:
    stance: prohibited
    text: We do not use your documents, prompts, or Content to train any AI or machine learning models.
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: superdocs-app
provenance_date: '2026-11-10'
provider_name: superdocs-app
provider_slug: superdocs-app
slug: superdocs-app-ai-preferences
source_date: '2026-11-10'
source_filename: superdocs-app-ai-preferences.yml
source_heading: AI Preferences
source_page: https://typebar.ai/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: superdocs-app\naid: superdocs-app\nurl: https://typebar.ai/terms\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: We do not use your documents, prompts, or Content to train any AI or machine learning models.\ntrain_genai:\n  stance: prohibited\n  text: We do not use your documents, prompts, or Content to train any AI or machine learning models.\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: conditional\n  text: Access the Service through automated means (bots, scrapers, crawlers) except through the API as permitted\n\
  \    by your Subscription Plan\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://typebar.ai/llms.txt\n  x-probed: https://typebar.ai\n"
source_yaml_url: https://artifacts.apis.io/superdocs-app/ai-preferences/superdocs-app-ai-preferences.yml
stated_fields:
- train_ai
- train_genai
- agent_actions
summary_line: 3 quoted statements, read from superdocs-app's own page on 2026-11-10.
synthetic: false
tags:
- Artificial Intelligence
- Document Editing
- REST API
- MCP
- Software-as-a-Service
---
