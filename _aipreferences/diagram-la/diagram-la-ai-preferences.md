---
api_specs:
- filename: diagram-la-diagrams-api-openapi.yml
  format: yaml
  label: Diagram Diagrams API
  slug: diagram-la-diagrams-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/diagram-la/openapi/diagram-la-diagrams-api-openapi.yml
- filename: diagram-la-projects-api-openapi.yml
  format: yaml
  label: Diagram Projects API
  slug: diagram-la-projects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/diagram-la/openapi/diagram-la-projects-api-openapi.yml
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: allowed
    text: You or the AI tools you connect publish them through our MCP server or API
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
    llms_txt_url: https://diagram.la/llms.txt
    x-probed: https://diagram.la
  train_ai:
    stance: prohibited
    text: We don't use your diagrams to train AI models and don't sell them.
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Diagram
provenance_date: '2026-11-09'
provider_name: Diagram
provider_slug: diagram-la
slug: diagram-la-ai-preferences
source_date: '2026-11-09'
source_filename: diagram-la-ai-preferences.yml
source_heading: AI Preferences
source_page: https://diagram.la/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Diagram\naid: diagram-la\nurl: https://diagram.la/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: We don't use your diagrams to train AI models and don't sell them.\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: allowed\n  text: You or the AI tools you connect publish them through our MCP server or API\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://diagram.la/llms.txt\n\
  \  x-probed: https://diagram.la\n"
source_yaml_url: https://artifacts.apis.io/diagram-la/ai-preferences/diagram-la-ai-preferences.yml
stated_fields:
- train_ai
- agent_actions
summary_line: 2 quoted statements, read from Diagram's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Diagramming
- Visualization
- Artificial Intelligence
- MCP
- Collaboration
- Developer Tools
---
