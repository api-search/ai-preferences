---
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
    stance: unstated
    text: null
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: null
    x-probed: https://tryvela.ai
  train_ai:
    stance: conditional
    text: We do not sell your content or use it to train third-party foundation models.
  train_genai:
    stance: conditional
    text: We do not sell your content or use it to train third-party foundation models.
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Vela
provenance_date: '2026-11-10'
provider_name: Vela
provider_slug: vela
slug: vela-ai-preferences
source_date: '2026-11-10'
source_filename: vela-ai-preferences.yml
source_heading: AI Preferences
source_page: https://tryvela.ai/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Vela\naid: vela\nurl: https://tryvela.ai/terms\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: conditional\n  text: We do not sell your content or use it to train third-party foundation models.\ntrain_genai:\n  stance: conditional\n  text: We do not sell your content or use it to train third-party foundation models.\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: unstated\n  text: null\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url:\
  \ null\n  x-probed: https://tryvela.ai\n"
source_yaml_url: https://artifacts.apis.io/vela/ai-preferences/vela-ai-preferences.yml
stated_fields:
- train_ai
- train_genai
summary_line: 2 quoted statements, read from Vela's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Scheduling
- Artificial Intelligence
- AI Agents
- Meetings
- Calendar
- Recruiting
- Productivity
---
