---
claim_count: 3
description: ''
doc:
  agent_actions:
    stance: conditional
    text: automate abusive traffic
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: allowed
    text: The Service uses automated and artificial-intelligence systems to analyze submitted artwork and instructions, plan a drawing order, optionally combine narration, and generate a scribe-style animation.
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: https://scribble.boringstuff.club/llms.txt
    x-probed: https://boringstuff.club
  train_ai:
    stance: conditional
    text: It does not authorize model training unless you separately and affirmatively complete the Service Improvement Opt-In described below.
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Boring Stuff Club
provenance_date: '2026-11-09'
provider_name: Boring Stuff Club
provider_slug: boringstuff-club
slug: boringstuff-club-ai-preferences
source_date: '2026-11-09'
source_filename: boringstuff-club-ai-preferences.yml
source_heading: AI Preferences
source_page: https://scribble.boringstuff.club/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Boring Stuff Club\naid: boringstuff-club\nurl: https://scribble.boringstuff.club/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: conditional\n  text: It does not authorize model training unless you separately and affirmatively complete the Service Improvement\n    Opt-In described below.\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: allowed\n  text: The Service uses automated and artificial-intelligence systems to analyze submitted artwork and instructions,\n    plan a drawing order, optionally combine narration, and generate a scribe-style animation.\nagent_onboarding:\n  stance:\
  \ unstated\n  text: null\nagent_actions:\n  stance: conditional\n  text: automate abusive traffic\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://scribble.boringstuff.club/llms.txt\n  x-probed: https://boringstuff.club\n"
source_yaml_url: https://artifacts.apis.io/boringstuff-club/ai-preferences/boringstuff-club-ai-preferences.yml
stated_fields:
- train_ai
- ai_use
- agent_actions
summary_line: 3 quoted statements, read from Boring Stuff Club's own page on 2026-11-09.
synthetic: false
tags:
- Animation
- Illustration
- Product Demo
- Education
---
