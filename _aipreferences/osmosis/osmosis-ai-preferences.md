---
api_specs:
- filename: osmosis-agent-api-openapi.yml
  format: yaml
  label: Osmosis Agent API
  slug: osmosis-agent-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/osmosis/openapi/osmosis-agent-api-openapi.yml
- filename: osmosis-knowledge-api-openapi.yml
  format: yaml
  label: Osmosis Knowledge API
  slug: osmosis-knowledge-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/osmosis/openapi/osmosis-knowledge-api-openapi.yml
- filename: osmosis-osmosis-agent-improvement-api-api-openapi.yml
  format: yaml
  label: Osmosis Agent Improvement API
  slug: osmosis-osmosis-agent-improvement-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/osmosis/openapi/osmosis-osmosis-agent-improvement-api-api-openapi.yml
claim_count: 3
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: Engage in any automated use of the system, such as using scripts to send comments or messages, or using any data mining, robots, or similar data gathering and extraction tools.
  agent_onboarding:
    stance: prohibited
    text: creating user accounts by automated means or under false pretenses.
  agent_purchases:
    stance: prohibited
    text: Use a buying agent or purchasing agent to make purchases on the Services.
  ai_use:
    stance: unstated
    text: Osmosis processes personal data to operate and improve platform features that rely on artificial intelligence (AI).
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: null
    x-probed: https://osmosis.ai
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
name: Osmosis
provenance_date: '2026-11-10'
provider_name: Osmosis
provider_slug: osmosis
slug: osmosis-ai-preferences
source_date: '2026-11-10'
source_filename: osmosis-ai-preferences.yml
source_heading: AI Preferences
source_page: https://osmosis.ai/legal/terms-of-service
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Osmosis\naid: osmosis\nurl: https://osmosis.ai/legal/terms-of-service\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: Osmosis processes personal data to operate and improve platform features that rely on artificial intelligence\n    (AI).\nagent_onboarding:\n  stance: prohibited\n  text: creating user accounts by automated means or under false pretenses.\nagent_actions:\n  stance: prohibited\n  text: Engage in any automated use of the system, such as using scripts to send comments or messages, or using\n\
  \    any data mining, robots, or similar data gathering and extraction tools.\nagent_purchases:\n  stance: prohibited\n  text: Use a buying agent or purchasing agent to make purchases on the Services.\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://osmosis.ai\n"
source_yaml_url: https://artifacts.apis.io/osmosis/ai-preferences/osmosis-ai-preferences.yml
stated_fields:
- agent_onboarding
- agent_actions
- agent_purchases
summary_line: 3 quoted statements, read from Osmosis's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Artificial Intelligence
- Reinforcement Learning
- LLM
- Post-Training
- Model Training
- Agents
- Machine Learning
- Developer Tools
---
