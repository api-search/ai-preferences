---
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: use this Platform, or any tools offered through this Platform, in a manner which; or (b) upload, post, transmit or otherwise make available through this Platform any material which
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
    x-probed: https://www.bupa.com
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
name: Bupa
provenance_date: '2026-11-09'
provider_name: Bupa
provider_slug: bupa
slug: bupa-ai-preferences
source_date: '2026-11-09'
source_filename: bupa-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.bupa.com.au/terms-and-conditions
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Bupa\naid: bupa\nurl: https://www.bupa.com.au/terms-and-conditions\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: use this Platform, or any tools offered through this Platform, in a manner which; or (b) upload, post, transmit\n    or otherwise make available through this Platform any material which\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals:\
  \ false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://www.bupa.com\n"
source_yaml_url: https://artifacts.apis.io/bupa/ai-preferences/bupa-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from Bupa's own page on 2026-11-09.
synthetic: false
tags:
- Insurance
- United Kingdom
- Health Insurance
- Life and Health
- Carrier
- Healthcare
- Aged Care
- Claims
- Policy Administration
---
