---
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: 当社提供のインターフェース以外の方法で当社サービスにアクセスを試みる行為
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
    x-probed: https://biz.trustdock.io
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
name: Trustdock
provenance_date: '2026-11-10'
provider_name: Trustdock
provider_slug: trustdock
slug: trustdock-ai-preferences
source_date: '2026-11-10'
source_filename: trustdock-ai-preferences.yml
source_heading: AI Preferences
source_page: https://biz.trustdock.io/terms/identity/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Trustdock\naid: trustdock\nurl: https://biz.trustdock.io/terms/identity/\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: 当社提供のインターフェース以外の方法で当社サービスにアクセスを試みる行為\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://biz.trustdock.io\n"
source_yaml_url: https://artifacts.apis.io/trustdock/ai-preferences/trustdock-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from Trustdock's own page on 2026-11-10.
synthetic: false
tags:
- Company
- eKYC
- Identity Verification
- KYC
- Digital Identity
- Authentication
- RegTech
- Fintech
- Japan
---
