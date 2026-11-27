---
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: conditional
    text: access any content available through the Services through any technology or means other than those authorized by us on the MelodyArc Platform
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
    llms_txt_url: https://melodyarc.com/llms.txt
    x-probed: https://melodyarc.com
  train_ai:
    stance: conditional
    text: to develop and train MelodyArc's artificial intelligence and machine learning capabilities
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: MelodyArc
provenance_date: '2026-11-10'
provider_name: MelodyArc
provider_slug: melodyarc
slug: melodyarc-ai-preferences
source_date: '2026-11-10'
source_filename: melodyarc-ai-preferences.yml
source_heading: AI Preferences
source_page: https://melodyarc.com/terms-and-conditions
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: MelodyArc\naid: melodyarc\nurl: https://melodyarc.com/terms-and-conditions\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: conditional\n  text: to develop and train MelodyArc's artificial intelligence and machine learning capabilities\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: conditional\n  text: access any content available through the Services through any technology or means other than those authorized\n    by us on the MelodyArc Platform\nagent_purchases:\n  stance: unstated\n\
  \  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://melodyarc.com/llms.txt\n  x-probed: https://melodyarc.com\n"
source_yaml_url: https://artifacts.apis.io/melodyarc/ai-preferences/melodyarc-ai-preferences.yml
stated_fields:
- train_ai
- agent_actions
summary_line: 2 quoted statements, read from MelodyArc's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Artificial Intelligence
- Workflow Automation
- Orchestration
- AI Agents
- Governance
- Enterprise
- Human-in-the-Loop
---
