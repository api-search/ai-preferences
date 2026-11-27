---
api_specs:
- filename: crescendo-mcp-api-openapi.yml
  format: yaml
  label: Crescendo MCP API
  slug: crescendo-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/crescendo/openapi/crescendo-mcp-api-openapi.yml
- filename: crescendo-provisioning-api-openapi.yml
  format: yaml
  label: Crescendo Provisioning API
  slug: crescendo-provisioning-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/crescendo/openapi/crescendo-provisioning-api-openapi.yml
- filename: crescendo-reporting-api-openapi.yml
  format: yaml
  label: Crescendo Reporting API
  slug: crescendo-reporting-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/crescendo/openapi/crescendo-reporting-api-openapi.yml
- filename: crescendo-service-api-openapi.yml
  format: yaml
  label: Crescendo Service API
  slug: crescendo-service-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/crescendo/openapi/crescendo-service-api-openapi.yml
- filename: crescendo-voc-api-openapi.yml
  format: yaml
  label: Crescendo VOC API
  slug: crescendo-voc-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/crescendo/openapi/crescendo-voc-api-openapi.yml
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: 'use any automated system, software, or process, including but not limited to software or automated agents or scripts, to:'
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
    x-probed: https://www.crescendo.ai
  train_ai:
    stance: prohibited
    text: use any data or content from the Site, either directly or indirectly, to train or develop any artificial intelligence or machine learning models or systems.
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Crescendo
provenance_date: '2026-11-09'
provider_name: Crescendo
provider_slug: crescendo
slug: crescendo-ai-preferences
source_date: '2026-11-09'
source_filename: crescendo-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.crescendo.ai/policies/website-terms-of-use
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Crescendo\naid: crescendo\nurl: https://www.crescendo.ai/policies/website-terms-of-use\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: use any data or content from the Site, either directly or indirectly, to train or develop any artificial\n    intelligence or machine learning models or systems.\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: 'use any automated system, software, or process, including but not limited to software or automated agents\n\
  \    or scripts, to:'\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://www.crescendo.ai\n"
source_yaml_url: https://artifacts.apis.io/crescendo/ai-preferences/crescendo-ai-preferences.yml
stated_fields:
- train_ai
- agent_actions
summary_line: 2 quoted statements, read from Crescendo's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Customer Experience
- Customer Service
- Artificial Intelligence
- AI Agents
- Contact Center
- Conversational AI
- Voice of Customer
- MCP
- Platform
- Automation
---
