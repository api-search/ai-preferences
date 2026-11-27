---
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: use automation software (bots), hacks, modifications (mods) or any other unauthorized third-party software designed to modify the Services or impersonate an individual or entity via the Services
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
    aipref_header: null
    content_signals: null
    llms_txt_url: null
    x-probed: https://atrium.art
  train_ai:
    stance: prohibited
    text: We will not use any Content created using the Services for training purposes or any other use in any Atrium Services except as may be necessary
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Atrium
provenance_date: '2026-11-09'
provider_name: Atrium
provider_slug: atrium-art
slug: atrium-art-ai-preferences
source_date: '2026-11-09'
source_filename: atrium-art-ai-preferences.yml
source_heading: AI Preferences
source_page: https://atrium.art/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Atrium\naid: atrium-art\nurl: https://atrium.art/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: We will not use any Content created using the Services for training purposes or any other use in any Atrium\n    Services except as may be necessary\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: use automation software (bots), hacks, modifications (mods) or any other unauthorized third-party software\n    designed to modify the Services or impersonate\
  \ an individual or entity via the Services\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: null\n  content_signals: null\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://atrium.art\n"
source_yaml_url: https://artifacts.apis.io/atrium-art/ai-preferences/atrium-art-ai-preferences.yml
stated_fields:
- train_ai
- agent_actions
summary_line: 2 quoted statements, read from Atrium's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Healthcare
- Digital Health
- Interoperability
---
