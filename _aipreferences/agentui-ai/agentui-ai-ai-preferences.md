---
api_specs:
- filename: agentui-ai-openapi-generated.yml
  format: yaml
  label: agentui-ai API
  slug: agentui-ai-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agentui-ai/openapi/_ae-authored/agentui-ai-openapi-generated.yml
claim_count: 3
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: Engage in any automated use of the system, such as using scripts to send comments or messages, or using any data mining, robots, or similar data gathering and extraction tools.
  agent_onboarding:
    stance: prohibited
    text: creating user accounts by automated means or under false pretenses .
  agent_purchases:
    stance: prohibited
    text: Use a buying agent or purchasing agent to make purchases on the Services.
  ai_use:
    stance: unstated
    text: null
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: https://www.agentui.ai/llms.txt
    x-probed: https://agentui.ai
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
name: agentui-ai
provenance_date: '2026-11-09'
provider_name: agentui-ai
provider_slug: agentui-ai
slug: agentui-ai-ai-preferences
source_date: '2026-11-09'
source_filename: agentui-ai-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.agentui.ai/en/terms/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: agentui-ai\naid: agentui-ai\nurl: https://www.agentui.ai/en/terms/\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: prohibited\n  text: creating user accounts by automated means or under false pretenses .\nagent_actions:\n  stance: prohibited\n  text: Engage in any automated use of the system, such as using scripts to send comments or messages, or using\n    any data mining, robots, or similar data gathering and extraction tools.\nagent_purchases:\n  stance: prohibited\n\
  \  text: Use a buying agent or purchasing agent to make purchases on the Services.\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://www.agentui.ai/llms.txt\n  x-probed: https://agentui.ai\n"
source_yaml_url: https://artifacts.apis.io/agentui-ai/ai-preferences/agentui-ai-ai-preferences.yml
stated_fields:
- agent_onboarding
- agent_actions
- agent_purchases
summary_line: 3 quoted statements, read from agentui-ai's own page on 2026-11-09.
synthetic: false
tags:
- Artificial Intelligence
- Internal Tools
- Automation
- No-Code
- LLM
- Company
---
