---
claim_count: 2
description: ''
doc:
  agent_actions:
    source: https://www.apkudo.com/legal/acceptable-use-policy
    stance: conditional
    text: use or launch any automated system, including, "robots," "spiders," or "offline readers," that sends more request messages to our servers in a given period of time than a human can reasonably produce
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
    x-probed: https://www.apkudo.com
  train_ai:
    stance: conditional
    text: We may use Customer Data in an anonymized manner for machine learning.
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Apkudo
provenance_date: '2026-11-09'
provider_name: Apkudo
provider_slug: apkudo
slug: apkudo-ai-preferences
source_date: '2026-11-09'
source_filename: apkudo-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.apkudo.com/legal/customer-terms-of-service
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Apkudo\naid: apkudo\nurl: https://www.apkudo.com/legal/customer-terms-of-service\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\n  truncated: true\n  sources:\n  - https://www.apkudo.com/legal/acceptable-use-policy\n  - https://www.apkudo.com/legal/customer-terms-of-service\ntrain_ai:\n  stance: conditional\n  text: We may use Customer Data in an anonymized manner for machine learning.\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: conditional\n  text: use or launch any automated system, including, \"robots,\"\
  \ \"spiders,\" or \"offline readers,\" that sends more\n    request messages to our servers in a given period of time than a human can reasonably produce\n  source: https://www.apkudo.com/legal/acceptable-use-policy\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://www.apkudo.com\n"
source_yaml_url: https://artifacts.apis.io/apkudo/ai-preferences/apkudo-ai-preferences.yml
stated_fields:
- train_ai
- agent_actions
summary_line: 2 quoted statements, read from Apkudo's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Connected Devices
- Mobile Devices
- Circular Economy
- Sustainability
- Supply Chain
- Robotics
- Device Diagnostics
- Trade-In
- IT Asset Disposition
- Telecommunications
---
