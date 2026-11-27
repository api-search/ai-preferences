---
claim_count: 3
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: access or use the Services other than by an Authorized User through the use of valid access credentials
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: allowed
    text: The Services include features and functionalities supported by Third-Party Products that utilize AI technologies.
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: https://www.context.ai/llms.txt
    x-probed: https://www.context.ai
  train_ai:
    stance: prohibited
    text: Context will only use Customer Data as necessary to provide Customer with the Services, comply with applicable law, and enforce Company’s policies.
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Context.ai *
provenance_date: '2026-11-09'
provider_name: Context.ai *
provider_slug: contextai
slug: contextai-ai-preferences
source_date: '2026-11-09'
source_filename: contextai-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.context.ai/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Context.ai *\naid: contextai\nurl: https://www.context.ai/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: Context will only use Customer Data as necessary to provide Customer with the Services, comply with applicable\n    law, and enforce Company’s policies.\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: allowed\n  text: The Services include features and functionalities supported by Third-Party Products that utilize AI technologies.\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: access or use the Services other\
  \ than by an Authorized User through the use of valid access credentials\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://www.context.ai/llms.txt\n  x-probed: https://www.context.ai\n"
source_yaml_url: https://artifacts.apis.io/contextai/ai-preferences/contextai-ai-preferences.yml
stated_fields:
- train_ai
- ai_use
- agent_actions
summary_line: 3 quoted statements, read from Context.ai *'s own page on 2026-11-09.
synthetic: false
tags:
- Company
- Artificial Intelligence
- AI Agents
- Enterprise AI
- Agent Platform
- LLM
- Automation
- Evaluation
---
