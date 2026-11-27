---
claim_count: 3
description: ''
doc:
  agent_actions:
    stance: unstated
    text: null
  agent_onboarding:
    stance: prohibited
    text: Utilize automation in account creation or to engage in spammy behavior
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: unstated
    text: null
  signals:
    ai_txt_url: null
    aipref_header: null
    content_signals: null
    llms_txt_url: null
    x-probed: https://vercept.com
  train_ai:
    stance: conditional
    text: Vercept did not train models on Customer Content obtained through the Services unless Customer expressly opted in to such training through the designated settings or configuration interface
  train_genai:
    stance: conditional
    text: Vercept did not train models on Customer Content obtained through the Services unless Customer expressly opted in to such training through the designated settings or configuration interface
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Vercept
provenance_date: '2026-11-10'
provider_name: Vercept
provider_slug: vercept
slug: vercept-ai-preferences
source_date: '2026-11-10'
source_filename: vercept-ai-preferences.yml
source_heading: AI Preferences
source_page: https://vercept.com/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Vercept\naid: vercept\nurl: https://vercept.com/terms\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: conditional\n  text: Vercept did not train models on Customer Content obtained through the Services unless Customer expressly\n    opted in to such training through the designated settings or configuration interface\ntrain_genai:\n  stance: conditional\n  text: Vercept did not train models on Customer Content obtained through the Services unless Customer expressly\n    opted in to such training through the designated settings or configuration interface\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n\
  \  stance: prohibited\n  text: Utilize automation in account creation or to engage in spammy behavior\nagent_actions:\n  stance: unstated\n  text: null\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: null\n  content_signals: null\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://vercept.com\n"
source_yaml_url: https://artifacts.apis.io/vercept/ai-preferences/vercept-ai-preferences.yml
stated_fields:
- train_ai
- train_genai
- agent_onboarding
summary_line: 3 quoted statements, read from Vercept's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Artificial Intelligence
- AI Agents
- Computer Use
- Desktop Automation
- Productivity
---
