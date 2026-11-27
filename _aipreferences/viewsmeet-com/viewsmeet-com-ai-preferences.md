---
api_specs:
- filename: viewsmeet-com-agent-api-openapi.yml
  format: yaml
  label: ViewsMeet Agent API
  slug: viewsmeet-com-agent-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/viewsmeet-com/openapi/viewsmeet-com-agent-api-openapi.yml
- filename: viewsmeet-com-agents-api-openapi.yml
  format: yaml
  label: ViewsMeet Agents API
  slug: viewsmeet-com-agents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/viewsmeet-com/openapi/viewsmeet-com-agents-api-openapi.yml
- filename: viewsmeet-com-assessments-api-openapi.yml
  format: yaml
  label: ViewsMeet Assessments API
  slug: viewsmeet-com-assessments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/viewsmeet-com/openapi/viewsmeet-com-assessments-api-openapi.yml
- filename: viewsmeet-com-connections-api-openapi.yml
  format: yaml
  label: ViewsMeet Connections API
  slug: viewsmeet-com-connections-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/viewsmeet-com/openapi/viewsmeet-com-connections-api-openapi.yml
- filename: viewsmeet-com-experiments-api-openapi.yml
  format: yaml
  label: ViewsMeet Experiments API
  slug: viewsmeet-com-experiments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/viewsmeet-com/openapi/viewsmeet-com-experiments-api-openapi.yml
- filename: viewsmeet-com-mcp-api-openapi.yml
  format: yaml
  label: ViewsMeet MCP API
  slug: viewsmeet-com-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/viewsmeet-com/openapi/viewsmeet-com-mcp-api-openapi.yml
- filename: viewsmeet-com-personality-api-openapi.yml
  format: yaml
  label: ViewsMeet Personality API
  slug: viewsmeet-com-personality-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/viewsmeet-com/openapi/viewsmeet-com-personality-api-openapi.yml
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: conditional
    text: Personality perception, Know Me, and Group Picks paths may be used only with an explicitly supplied private code.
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
    llms_txt_url: https://viewsmeet.com/llms.txt
    x-probed: https://viewsmeet.com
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
name: ViewsMeet
provenance_date: '2026-11-10'
provider_name: ViewsMeet
provider_slug: viewsmeet-com
slug: viewsmeet-com-ai-preferences
source_date: '2026-11-10'
source_filename: viewsmeet-com-ai-preferences.yml
source_heading: AI Preferences
source_page: https://viewsmeet.com/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: ViewsMeet\naid: viewsmeet-com\nurl: https://viewsmeet.com/terms\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: conditional\n  text: Personality perception, Know Me, and Group Picks paths may be used only with an explicitly supplied private\n    code.\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://viewsmeet.com/llms.txt\n\
  \  x-probed: https://viewsmeet.com\n"
source_yaml_url: https://artifacts.apis.io/viewsmeet-com/ai-preferences/viewsmeet-com-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from ViewsMeet's own page on 2026-11-10.
synthetic: false
tags:
- Social
- Games
- Personality Assessment
- Surveys & Polls
- Agent-Native
- MCP
- A2A
- Research
- Psychology
- Consumer
- Cloudflare Workers
---
