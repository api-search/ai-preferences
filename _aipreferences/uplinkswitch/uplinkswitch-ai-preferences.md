---
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: Uplink Switch LLC may suspend or close an account it finds abusing the service, automatically and without notice.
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
    llms_txt_url: https://uplinkswitch.ai/llms.txt
    x-probed: https://uplinkswitch.ai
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
name: UplinkSwitch
provenance_date: '2026-11-10'
provider_name: UplinkSwitch
provider_slug: uplinkswitch
slug: uplinkswitch-ai-preferences
source_date: '2026-11-10'
source_filename: uplinkswitch-ai-preferences.yml
source_heading: AI Preferences
source_page: https://uplinkswitch.ai/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: UplinkSwitch\naid: uplinkswitch\nurl: https://uplinkswitch.ai/terms\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: Uplink Switch LLC may suspend or close an account it finds abusing the service, automatically and without\n    notice.\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://uplinkswitch.ai/llms.txt\n\
  \  x-probed: https://uplinkswitch.ai\n"
source_yaml_url: https://artifacts.apis.io/uplinkswitch/ai-preferences/uplinkswitch-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from UplinkSwitch's own page on 2026-11-10.
synthetic: false
tags:
- Artificial Intelligence
- LLM
- Gateways
- Reseller
- Platform
---
