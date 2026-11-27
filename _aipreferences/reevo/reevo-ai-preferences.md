---
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: (vi) access or search the Services (or download any data or content contained therein or transmitted thereby) through the use of any engine, software, tool, agent, device or mechanism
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
    llms_txt_url: null
    x-probed: https://www.reevo.ai
  train_ai:
    stance: prohibited
    text: For clarity, Reevo will not use Customer Materials or Output to train or fine-tune any AI/ML models
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Reevo
provenance_date: '2026-11-10'
provider_name: Reevo
provider_slug: reevo
slug: reevo-ai-preferences
source_date: '2026-11-10'
source_filename: reevo-ai-preferences.yml
source_heading: AI Preferences
source_page: https://reevo.ai/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Reevo\naid: reevo\nurl: https://reevo.ai/terms\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: For clarity, Reevo will not use Customer Materials or Output to train or fine-tune any AI/ML models\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: (vi) access or search the Services (or download any data or content contained therein or transmitted thereby)\n    through the use of any engine, software, tool, agent, device or mechanism\nagent_purchases:\n\
  \  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://www.reevo.ai\n"
source_yaml_url: https://artifacts.apis.io/reevo/ai-preferences/reevo-ai-preferences.yml
stated_fields:
- train_ai
- agent_actions
summary_line: 2 quoted statements, read from Reevo's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Artificial Intelligence
- Sales
- CRM
- Revenue Operations
- Sales Automation
- Lead Generation
- Agents
- MCP
- Sales Engagement
- A2A
---
