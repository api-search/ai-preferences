---
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: You shall not create or use any program, tags, markers, bots, mousetraps, hijackers or other similar computer routines or sub-routines to automatically access or manipulate the Services.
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
    content_signals: true
    llms_txt_url: https://strangeworks.com/llms.txt
    x-probed: https://strangeworks.com
  train_ai:
    stance: conditional
    text: All Raw Data becomes part of the Software's training pool permanently, even after the end of the contract period. The Customer retains the option to preclude the inclusion of their Raw Data in the Software's training pool by activating a specific setting while using the Software.
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Strangeworks
provenance_date: '2026-11-10'
provider_name: Strangeworks
provider_slug: strangeworks
slug: strangeworks-ai-preferences
source_date: '2026-11-10'
source_filename: strangeworks-ai-preferences.yml
source_heading: AI Preferences
source_page: https://strangeworks.com/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Strangeworks\naid: strangeworks\nurl: https://strangeworks.com/terms\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\n  truncated: true\ntrain_ai:\n  stance: conditional\n  text: All Raw Data becomes part of the Software's training pool permanently, even after the end of the contract\n    period. The Customer retains the option to preclude the inclusion of their Raw Data in the Software's training\n    pool by activating a specific setting while using the Software.\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance:\
  \ prohibited\n  text: You shall not create or use any program, tags, markers, bots, mousetraps, hijackers or other similar computer\n    routines or sub-routines to automatically access or manipulate the Services.\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: true\n  ai_txt_url: null\n  llms_txt_url: https://strangeworks.com/llms.txt\n  x-probed: https://strangeworks.com\n"
source_yaml_url: https://artifacts.apis.io/strangeworks/ai-preferences/strangeworks-ai-preferences.yml
stated_fields:
- train_ai
- agent_actions
summary_line: 2 quoted statements, read from Strangeworks's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Quantum Computing
- Optimization
- High Performance Computing
- Artificial Intelligence
- Developer Platform
- GraphQL
- Compute
- Scientific Computing
- Operations Research
---
