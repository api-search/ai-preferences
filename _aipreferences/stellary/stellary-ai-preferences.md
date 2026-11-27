---
claim_count: 3
description: ''
doc:
  agent_actions:
    stance: conditional
    text: Not use automated means to access the Service except through our official API
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: allowed
    text: Your prompts and project data may be sent to third-party AI providers for processing
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: https://stellary.co/llms.txt
    x-probed: https://www.stellary.co
  train_ai:
    stance: prohibited
    text: No AI provider is granted training rights on your data through Stellary ' s use of their services.
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Stellary
provenance_date: '2026-11-10'
provider_name: Stellary
provider_slug: stellary
slug: stellary-ai-preferences
source_date: '2026-11-10'
source_filename: stellary-ai-preferences.yml
source_heading: AI Preferences
source_page: https://stellary.co/terms/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Stellary\naid: stellary\nurl: https://stellary.co/terms/\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: No AI provider is granted training rights on your data through Stellary ' s use of their services.\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: allowed\n  text: Your prompts and project data may be sent to third-party AI providers for processing\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: conditional\n  text: Not use automated means to access the Service except through our official API\nagent_purchases:\n  stance: unstated\n\
  \  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://stellary.co/llms.txt\n  x-probed: https://www.stellary.co\n"
source_yaml_url: https://artifacts.apis.io/stellary/ai-preferences/stellary-ai-preferences.yml
stated_fields:
- train_ai
- ai_use
- agent_actions
summary_line: 3 quoted statements, read from Stellary's own page on 2026-11-10.
synthetic: false
tags:
- Project Management
- Productivity
- AI Agents
- Agent Orchestration
- MCP
- Remote MCP
- Developer Tools
- Software-as-a-Service
- Collaboration
---
