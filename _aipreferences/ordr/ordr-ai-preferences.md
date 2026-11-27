---
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: '"Crawls," "scrapes," or "spiders" any page, data or portion of or relating to the Website or Content (through use of manual or automated means);'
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
    x-probed: https://ordr.net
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
name: Ordr
provenance_date: '2026-11-10'
provider_name: Ordr
provider_slug: ordr
slug: ordr-ai-preferences
source_date: '2026-11-10'
source_filename: ordr-ai-preferences.yml
source_heading: AI Preferences
source_page: https://ordr.net/terms-of-use
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Ordr\naid: ordr\nurl: https://ordr.net/terms-of-use\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: '\"Crawls,\" \"scrapes,\" or \"spiders\" any page, data or portion of or relating to the Website or Content (through\n    use of manual or automated means);'\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url:\
  \ null\n  x-probed: https://ordr.net\n"
source_yaml_url: https://artifacts.apis.io/ordr/ai-preferences/ordr-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from Ordr's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Security
- Cybersecurity
- Connected Device Security
- IoT
- OT Security
- IoMT
- Asset Intelligence
- CAASM
- Healthcare
- Network Segmentation
---
