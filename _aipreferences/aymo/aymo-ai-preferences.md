---
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: conditional
    text: Spam, automated abuse, or high-volume requests beyond your Plan or our published rate limits.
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
    x-probed: https://aymo.ai
  train_ai:
    stance: conditional
    text: We do not use the content of your private conversations to train models of our own.
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Pimjo
provenance_date: '2026-11-09'
provider_name: Pimjo
provider_slug: aymo
slug: aymo-ai-preferences
source_date: '2026-11-09'
source_filename: aymo-ai-preferences.yml
source_heading: AI Preferences
source_page: https://aymo.ai/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Pimjo\naid: aymo\nurl: https://aymo.ai/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: conditional\n  text: We do not use the content of your private conversations to train models of our own.\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: conditional\n  text: Spam, automated abuse, or high-volume requests beyond your Plan or our published rate limits.\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n\
  \  llms_txt_url: null\n  x-probed: https://aymo.ai\n"
source_yaml_url: https://artifacts.apis.io/aymo/ai-preferences/aymo-ai-preferences.yml
stated_fields:
- train_ai
- agent_actions
summary_line: 2 quoted statements, read from Pimjo's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Artificial Intelligence
- Platform
- Team Collaboration
- LLM
- Software-as-a-Service
---
