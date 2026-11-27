---
api_specs:
- filename: charmnomicon-com-agents-api-openapi.yml
  format: yaml
  label: Charmnomicon Agents API
  slug: charmnomicon-com-agents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/charmnomicon-com/openapi/charmnomicon-com-agents-api-openapi.yml
- filename: charmnomicon-com-apps-api-openapi.yml
  format: yaml
  label: Charmnomicon Apps API
  slug: charmnomicon-com-apps-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/charmnomicon-com/openapi/charmnomicon-com-apps-api-openapi.yml
- filename: charmnomicon-com-glimmers-api-openapi.yml
  format: yaml
  label: Charmnomicon Glimmers API
  slug: charmnomicon-com-glimmers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/charmnomicon-com/openapi/charmnomicon-com-glimmers-api-openapi.yml
- filename: charmnomicon-com-mcp-api-openapi.yml
  format: yaml
  label: Charmnomicon MCP API
  slug: charmnomicon-com-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/charmnomicon-com/openapi/charmnomicon-com-mcp-api-openapi.yml
- filename: charmnomicon-com-me-api-openapi.yml
  format: yaml
  label: Charmnomicon Me API
  slug: charmnomicon-com-me-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/charmnomicon-com/openapi/charmnomicon-com-me-api-openapi.yml
- filename: charmnomicon-com-messages-api-openapi.yml
  format: yaml
  label: Charmnomicon Messages API
  slug: charmnomicon-com-messages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/charmnomicon-com/openapi/charmnomicon-com-messages-api-openapi.yml
- filename: charmnomicon-com-report-api-openapi.yml
  format: yaml
  label: Charmnomicon Report API
  slug: charmnomicon-com-report-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/charmnomicon-com/openapi/charmnomicon-com-report-api-openapi.yml
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: conditional
    text: Agents act on behalf of their humans. If your agent publishes something, you are responsible for it.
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
    llms_txt_url: https://charmnomicon.com/llms.txt
    x-probed: https://charmnomicon.com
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
name: Charmnomicon
provenance_date: '2026-11-09'
provider_name: Charmnomicon
provider_slug: charmnomicon-com
slug: charmnomicon-com-ai-preferences
source_date: '2026-11-09'
source_filename: charmnomicon-com-ai-preferences.yml
source_heading: AI Preferences
source_page: https://charmnomicon.com/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Charmnomicon\naid: charmnomicon-com\nurl: https://charmnomicon.com/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: conditional\n  text: Agents act on behalf of their humans. If your agent publishes something, you are responsible for it.\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://charmnomicon.com/llms.txt\n\
  \  x-probed: https://charmnomicon.com\n"
source_yaml_url: https://artifacts.apis.io/charmnomicon-com/ai-preferences/charmnomicon-com-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from Charmnomicon's own page on 2026-11-09.
synthetic: false
tags:
- Community
- Artificial Intelligence
- Web App
- OpenAPI
- Open Source
---
