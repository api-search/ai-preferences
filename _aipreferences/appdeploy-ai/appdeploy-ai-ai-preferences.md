---
api_specs:
- filename: appdeploy-ai-mcp-api-openapi.yml
  format: yaml
  label: appdeploy-ai MCP API
  slug: appdeploy-ai-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/appdeploy-ai/openapi/appdeploy-ai-mcp-api-openapi.yml
- filename: appdeploy-ai-oauth-discovery-api-openapi.yml
  format: yaml
  label: appdeploy-ai OAuth discovery API
  slug: appdeploy-ai-oauth-discovery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/appdeploy-ai/openapi/appdeploy-ai-oauth-discovery-api-openapi.yml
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
    stance: unstated
    text: null
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: https://appdeploy.ai/llms.txt
    x-probed: https://appdeploy.ai
  train_ai:
    stance: conditional
    text: In exchange for access to the Service, you grant FreeBraavos LTD a worldwide, non-exclusive, royalty-free
  train_genai:
    stance: conditional
    text: Subject to the end-user data exclusion above, we may use, share, license, transfer, disclose or otherwise make available User Content, Deployment Data, Feedback Data, Derived Data
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: appdeploy-ai
provenance_date: '2026-11-09'
provider_name: appdeploy-ai
provider_slug: appdeploy-ai
slug: appdeploy-ai-ai-preferences
source_date: '2026-11-09'
source_filename: appdeploy-ai-ai-preferences.yml
source_heading: AI Preferences
source_page: https://appdeploy.ai/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: appdeploy-ai\naid: appdeploy-ai\nurl: https://appdeploy.ai/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: conditional\n  text: In exchange for access to the Service, you grant FreeBraavos LTD a worldwide, non-exclusive, royalty-free\ntrain_genai:\n  stance: conditional\n  text: Subject to the end-user data exclusion above, we may use, share, license, transfer, disclose or otherwise\n    make available User Content, Deployment Data, Feedback Data, Derived Data\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: unstated\n  text:\
  \ null\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://appdeploy.ai/llms.txt\n  x-probed: https://appdeploy.ai\n"
source_yaml_url: https://artifacts.apis.io/appdeploy-ai/ai-preferences/appdeploy-ai-ai-preferences.yml
stated_fields:
- train_ai
- train_genai
summary_line: 2 quoted statements, read from appdeploy-ai's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Artificial Intelligence
- Deployment
- Platform
- Low-Code
- Automation
---
