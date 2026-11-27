---
api_specs:
- filename: burrow-events-api-openapi.yml
  format: yaml
  label: Burrow Events API
  slug: burrow-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/burrow/openapi/burrow-events-api-openapi.yml
- filename: burrow-mcp-api-openapi.yml
  format: yaml
  label: Burrow MCP API
  slug: burrow-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/burrow/openapi/burrow-mcp-api-openapi.yml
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
    stance: allowed
    text: The Scout Agent and other AI-assisted features process your operational data to surface insights, generate summaries, and assist with configuration.
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: https://useburrow.com/llms.txt
    x-probed: https://useburrow.com
  train_ai:
    stance: prohibited
    text: Data sent to Anthropic is used solely for generating responses to your queries and is not used to train their models.
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Burrow
provenance_date: '2026-11-09'
provider_name: Burrow
provider_slug: burrow
slug: burrow-ai-preferences
source_date: '2026-11-09'
source_filename: burrow-ai-preferences.yml
source_heading: AI Preferences
source_page: https://useburrow.com/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Burrow\naid: burrow\nurl: https://useburrow.com/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: Data sent to Anthropic is used solely for generating responses to your queries and is not used to train\n    their models.\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: allowed\n  text: The Scout Agent and other AI-assisted features process your operational data to surface insights, generate\n    summaries, and assist with configuration.\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: unstated\n  text: null\nagent_purchases:\n  stance:\
  \ unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://useburrow.com/llms.txt\n  x-probed: https://useburrow.com\n"
source_yaml_url: https://artifacts.apis.io/burrow/ai-preferences/burrow-ai-preferences.yml
stated_fields:
- train_ai
- ai_use
summary_line: 2 quoted statements, read from Burrow's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Software-as-a-Service
- Reporting
- Automation
---
