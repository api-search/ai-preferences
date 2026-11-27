---
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: conditional
    text: OAuth-connected agents receive only the read scope and can be disconnected from the Account page.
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
    llms_txt_url: https://energypod.io/llms.txt
    x-probed: https://energypod.io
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
name: EnergyPod
provenance_date: '2026-11-09'
provider_name: EnergyPod
provider_slug: energypod-io
slug: energypod-io-ai-preferences
source_date: '2026-11-09'
source_filename: energypod-io-ai-preferences.yml
source_heading: AI Preferences
source_page: https://energypod.io/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: EnergyPod\naid: energypod-io\nurl: https://energypod.io/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: conditional\n  text: OAuth-connected agents receive only the read scope and can be disconnected from the Account page.\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: true\n  ai_txt_url: null\n  llms_txt_url: https://energypod.io/llms.txt\n  x-probed:\
  \ https://energypod.io\n"
source_yaml_url: https://artifacts.apis.io/energypod-io/ai-preferences/energypod-io-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from EnergyPod's own page on 2026-11-09.
synthetic: false
tags:
- Energy
- Podcasts
- Artificial Intelligence
- Weekly
- Media
---
