---
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: conditional
    text: use any robot, spider, site search/retrieval application, or other device to collect information about users for any unauthorized purpose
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
    llms_txt_url: https://www.ringcaptcha.com/llms.txt
    x-probed: https://ringcaptcha.com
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
name: RingCaptcha (ThriveCom)
provenance_date: '2026-11-10'
provider_name: RingCaptcha (ThriveCom)
provider_slug: thrivecom
slug: thrivecom-ai-preferences
source_date: '2026-11-10'
source_filename: thrivecom-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.ringcaptcha.com/terms-of-use
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: RingCaptcha (ThriveCom)\naid: thrivecom\nurl: https://www.ringcaptcha.com/terms-of-use\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: conditional\n  text: use any robot, spider, site search/retrieval application, or other device to collect information about users\n    for any unauthorized purpose\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: true\n  ai_txt_url:\
  \ null\n  llms_txt_url: https://www.ringcaptcha.com/llms.txt\n  x-probed: https://ringcaptcha.com\n"
source_yaml_url: https://artifacts.apis.io/thrivecom/ai-preferences/thrivecom-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from RingCaptcha (ThriveCom)'s own page on 2026-11-10.
synthetic: false
tags:
- Company
- Two-Factor Authentication
- Phone Verification
- One-Time Passcode
- SMS
- Voice
- Fraud Prevention
- Identity Verification
- Authentication
---
