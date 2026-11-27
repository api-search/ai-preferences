---
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: conditional
    text: use automated tools (such as bots or scripts) to access or interact with the Platform in a manner that violates usage limits or disrupts normal operations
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
    x-probed: https://bureau.id
  train_ai:
    stance: prohibited
    text: You shall not to create or derive any intellectual property—including software, code, or AI models—based on the Services, Platform, APIs, or SDKs
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Bureau
provenance_date: '2026-11-09'
provider_name: Bureau
provider_slug: bureau
slug: bureau-ai-preferences
source_date: '2026-11-09'
source_filename: bureau-ai-preferences.yml
source_heading: AI Preferences
source_page: https://bureau.id/terms-and-conditions
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Bureau\naid: bureau\nurl: https://bureau.id/terms-and-conditions\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: You shall not to create or derive any intellectual property—including software, code, or AI models—based\n    on the Services, Platform, APIs, or SDKs\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: conditional\n  text: use automated tools (such as bots or scripts) to access or interact with the Platform in a manner that violates\n    usage limits or disrupts\
  \ normal operations\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://bureau.id\n"
source_yaml_url: https://artifacts.apis.io/bureau/ai-preferences/bureau-ai-preferences.yml
stated_fields:
- train_ai
- agent_actions
summary_line: 2 quoted statements, read from Bureau's own page on 2026-11-09.
synthetic: false
tags:
- Fraud Prevention
- Identity Verification
- KYC
- AML
- Fintech
---
