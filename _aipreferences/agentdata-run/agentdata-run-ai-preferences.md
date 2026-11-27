---
api_specs:
- filename: agentdata-run-openapi-generated.yml
  format: yaml
  label: AgentData API
  slug: agentdata-run-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agentdata-run/openapi/_ae-authored/agentdata-run-openapi-generated.yml
claim_count: 3
description: ''
doc:
  agent_actions:
    stance: conditional
    text: Use automated tools to access the service except through our official API
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: allowed
    text: The service is available via our website, REST API, and MCP server, including through connectors in AI assistants such as Claude and ChatGPT.
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: https://agentdata.run/llms.txt
    x-probed: https://agentdata.run
  train_ai:
    stance: prohibited
    text: Use AgentData data to train, fine-tune, or develop machine learning or artificial intelligence models
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: AgentData
provenance_date: '2026-11-09'
provider_name: AgentData
provider_slug: agentdata-run
slug: agentdata-run-ai-preferences
source_date: '2026-11-09'
source_filename: agentdata-run-ai-preferences.yml
source_heading: AI Preferences
source_page: https://useagentdata.com/legal/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: AgentData\naid: agentdata-run\nurl: https://useagentdata.com/legal/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: Use AgentData data to train, fine-tune, or develop machine learning or artificial intelligence models\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: allowed\n  text: The service is available via our website, REST API, and MCP server, including through connectors in AI assistants\n    such as Claude and ChatGPT.\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: conditional\n  text: Use automated tools to access the service\
  \ except through our official API\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://agentdata.run/llms.txt\n  x-probed: https://agentdata.run\n"
source_yaml_url: https://artifacts.apis.io/agentdata-run/ai-preferences/agentdata-run-ai-preferences.yml
stated_fields:
- train_ai
- ai_use
- agent_actions
summary_line: 3 quoted statements, read from AgentData's own page on 2026-11-09.
synthetic: false
tags:
- Company
---
