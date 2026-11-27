---
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: allowed
    text: Agents using your credentials may inspect outputs and perform supported actions.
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
    llms_txt_url: https://ramus.dev/llms.txt
    x-probed: https://ramus.dev
  train_ai:
    stance: prohibited
    text: Ramus does not sell information or use Customer Content for advertising, model training, general product development, or unrelated reuse.
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: ramus-dev
provenance_date: '2026-11-10'
provider_name: ramus-dev
provider_slug: ramus-dev
slug: ramus-dev-ai-preferences
source_date: '2026-11-10'
source_filename: ramus-dev-ai-preferences.yml
source_heading: AI Preferences
source_page: https://ramus.dev/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: ramus-dev\naid: ramus-dev\nurl: https://ramus.dev/terms\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: Ramus does not sell information or use Customer Content for advertising, model training, general product\n    development, or unrelated reuse.\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: allowed\n  text: Agents using your credentials may inspect outputs and perform supported actions.\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header:\
  \ false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://ramus.dev/llms.txt\n  x-probed: https://ramus.dev\n"
source_yaml_url: https://artifacts.apis.io/ramus-dev/ai-preferences/ramus-dev-ai-preferences.yml
stated_fields:
- train_ai
- agent_actions
summary_line: 2 quoted statements, read from ramus-dev's own page on 2026-11-10.
synthetic: false
tags:
- Android
- Emulator
- Cloud
- Developer Tools
---
