---
api_specs:
- filename: ada-channels-api-openapi.yml
  format: yaml
  label: Ada Channels API
  slug: ada-channels-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ada/openapi/ada-channels-api-openapi.yml
- filename: ada-conversations-api-openapi.yml
  format: yaml
  label: Ada Conversations API
  slug: ada-conversations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ada/openapi/ada-conversations-api-openapi.yml
- filename: ada-custominstructions-api-openapi.yml
  format: yaml
  label: Ada Custom Instructions API
  slug: ada-custominstructions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ada/openapi/ada-custominstructions-api-openapi.yml
- filename: ada-deletechatterdata-api-openapi.yml
  format: yaml
  label: Ada Delete Chatter Data API
  slug: ada-deletechatterdata-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ada/openapi/ada-deletechatterdata-api-openapi.yml
- filename: ada-getdeletionjob-api-openapi.yml
  format: yaml
  label: Ada Get Deletion Job API
  slug: ada-getdeletionjob-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ada/openapi/ada-getdeletionjob-api-openapi.yml
- filename: ada-knowledge-api-openapi.yml
  format: yaml
  label: Ada Knowledge API
  slug: ada-knowledge-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ada/openapi/ada-knowledge-api-openapi.yml
- filename: ada-knowledge-articles-api-openapi.yml
  format: yaml
  label: Ada knowledge > articles API
  slug: ada-knowledge-articles-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ada/openapi/ada-knowledge-articles-api-openapi.yml
- filename: ada-knowledge-sources-api-openapi.yml
  format: yaml
  label: Ada knowledge > sources API
  slug: ada-knowledge-sources-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ada/openapi/ada-knowledge-sources-api-openapi.yml
- filename: ada-knowledge-tags-api-openapi.yml
  format: yaml
  label: Ada knowledge > tags API
  slug: ada-knowledge-tags-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ada/openapi/ada-knowledge-tags-api-openapi.yml
- filename: ada-messages-api-openapi.yml
  format: yaml
  label: Ada Messages API
  slug: ada-messages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ada/openapi/ada-messages-api-openapi.yml
- filename: ada-persona-api-openapi.yml
  format: yaml
  label: Ada Persona API
  slug: ada-persona-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ada/openapi/ada-persona-api-openapi.yml
- filename: ada-platformintegrations-api-openapi.yml
  format: yaml
  label: Ada Platform Integrations API
  slug: ada-platformintegrations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ada/openapi/ada-platformintegrations-api-openapi.yml
- filename: ada-submitdeletionrequest-api-openapi.yml
  format: yaml
  label: Ada Submit Deletion Request API
  slug: ada-submitdeletionrequest-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ada/openapi/ada-submitdeletionrequest-api-openapi.yml
- filename: ada-variables-api-openapi.yml
  format: yaml
  label: Ada Variables API
  slug: ada-variables-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ada/openapi/ada-variables-api-openapi.yml
- filename: ada-audit-log-api-openapi.yml
  format: yaml
  label: Ada Audit Log API
  slug: ada-audit-log-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ada/openapi/ada-audit-log-api-openapi.yml
- filename: ada-end-users-api-openapi.yml
  format: yaml
  label: Ada End Users API
  slug: ada-end-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ada/openapi/ada-end-users-api-openapi.yml
- filename: ada-webhook-management-api-openapi.yml
  format: yaml
  label: Ada Webhook Management API
  slug: ada-webhook-management-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ada/openapi/ada-webhook-management-api-openapi.yml
claim_count: 3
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
    text: components of the Services use generative artificial intelligence
  signals:
    ai_txt_url: null
    aipref_header: null
    content_signals: null
    llms_txt_url: https://www.ada.cx/llms.txt
    x-probed: https://www.ada.cx
  train_ai:
    stance: conditional
    text: Nothing in this Agreement shall restrict Ada Support from using Inputs for its own purposes, or for other customers, where such Inputs are generic in nature and do not include Confidential Information of Customer.
  train_genai:
    stance: conditional
    text: Ada Support may use Aggregated and Statistical Information to improve the Models.
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Ada
provenance_date: '2026-11-09'
provider_name: Ada
provider_slug: ada
slug: ada-ai-preferences
source_date: '2026-11-09'
source_filename: ada-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.ada.cx/legal/customer-terms-of-use/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Ada\naid: ada\nurl: https://www.ada.cx/legal/customer-terms-of-use/\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: conditional\n  text: Nothing in this Agreement shall restrict Ada Support from using Inputs for its own purposes, or for other\n    customers, where such Inputs are generic in nature and do not include Confidential Information of Customer.\ntrain_genai:\n  stance: conditional\n  text: Ada Support may use Aggregated and Statistical Information to improve the Models.\nai_use:\n  stance: allowed\n  text: components of the Services use generative artificial intelligence\nagent_onboarding:\n  stance:\
  \ unstated\n  text: null\nagent_actions:\n  stance: unstated\n  text: null\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: null\n  content_signals: null\n  ai_txt_url: null\n  llms_txt_url: https://www.ada.cx/llms.txt\n  x-probed: https://www.ada.cx\n"
source_yaml_url: https://artifacts.apis.io/ada/ai-preferences/ada-ai-preferences.yml
stated_fields:
- train_ai
- train_genai
- ai_use
summary_line: 3 quoted statements, read from Ada's own page on 2026-11-09.
synthetic: false
tags:
- Artificial Intelligence
- Customer Service
- Chatbots
- Automation
- Conversational AI
- Help Desk
- CRM
- Integration
- Knowledge Management
- Data Export
- Canada
---
