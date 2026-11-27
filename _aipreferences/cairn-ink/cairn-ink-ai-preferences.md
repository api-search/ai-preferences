---
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: conditional
    text: Agents and apps that hold your token or your OAuth grant act as you.
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: allowed
    text: let other people and their agents read and link to it
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: https://cairn.ink/llms.txt
    x-probed: https://cairn.ink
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
name: Cairn
provenance_date: '2026-11-09'
provider_name: Cairn
provider_slug: cairn-ink
slug: cairn-ink-ai-preferences
source_date: '2026-11-09'
source_filename: cairn-ink-ai-preferences.yml
source_heading: AI Preferences
source_page: https://cairn.ink/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Cairn\naid: cairn-ink\nurl: https://cairn.ink/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: allowed\n  text: let other people and their agents read and link to it\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: conditional\n  text: Agents and apps that hold your token or your OAuth grant act as you.\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://cairn.ink/llms.txt\n  x-probed:\
  \ https://cairn.ink\n"
source_yaml_url: https://artifacts.apis.io/cairn-ink/ai-preferences/cairn-ink-ai-preferences.yml
stated_fields:
- ai_use
- agent_actions
summary_line: 2 quoted statements, read from Cairn's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Artificial Intelligence
- Memory
- Platform
- Collaboration
---
