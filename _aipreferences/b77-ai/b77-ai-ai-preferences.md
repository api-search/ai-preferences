---
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: conditional
    text: Actions performed through a connected AI assistant count as your actions.
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: conditional
    text: data reaches your assistant only as the answer to an action you ask it to perform, when your assistant’s servers call the B77 integration.
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: null
    x-probed: https://b77.ai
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
name: b77-ai
provenance_date: '2026-11-09'
provider_name: b77-ai
provider_slug: b77-ai
slug: b77-ai-ai-preferences
source_date: '2026-11-09'
source_filename: b77-ai-ai-preferences.yml
source_heading: AI Preferences
source_page: https://b77.ai/legal/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: b77-ai\naid: b77-ai\nurl: https://b77.ai/legal/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: conditional\n  text: data reaches your assistant only as the answer to an action you ask it to perform, when your assistant’s\n    servers call the B77 integration.\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: conditional\n  text: Actions performed through a connected AI assistant count as your actions.\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header:\
  \ false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://b77.ai\n"
source_yaml_url: https://artifacts.apis.io/b77-ai/ai-preferences/b77-ai-ai-preferences.yml
stated_fields:
- ai_use
- agent_actions
summary_line: 2 quoted statements, read from b77-ai's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Artificial Intelligence
- Automation
- Enterprise
- Productivity
- Private
---
