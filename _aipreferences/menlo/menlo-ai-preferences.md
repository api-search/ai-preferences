---
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: conditional
    text: Use any automated system, such as "robots" or "spiders," to access the Website in a manner that sends more request messages to our servers than a human can reasonably produce.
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
    llms_txt_url: https://www.menlosecurity.com/llms.txt
    x-probed: https://www.menlosecurity.com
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
name: Menlo Security
provenance_date: '2026-11-10'
provider_name: Menlo Security
provider_slug: menlo
slug: menlo-ai-preferences
source_date: '2026-11-10'
source_filename: menlo-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.menlosecurity.com/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Menlo Security\naid: menlo\nurl: https://www.menlosecurity.com/terms\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: conditional\n  text: Use any automated system, such as \"robots\" or \"spiders,\" to access the Website in a manner that sends more\n    request messages to our servers than a human can reasonably produce.\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals:\
  \ false\n  ai_txt_url: null\n  llms_txt_url: https://www.menlosecurity.com/llms.txt\n  x-probed: https://www.menlosecurity.com\n"
source_yaml_url: https://artifacts.apis.io/menlo/ai-preferences/menlo-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from Menlo Security's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Security
- Cybersecurity
- Browser Security
- Enterprise Browser
- Browser Isolation
- Zero Trust
- Data Loss Prevention
- AI Agent Security
- Threat Prevention
---
