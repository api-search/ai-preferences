---
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: unstated
    text: null
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: allowed
    text: When we speak to you via telephone, you consent to your call being recorded and used for quality assurance purposes, including processing via AI technologies.
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: null
    x-probed: https://transcarent.com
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
name: Transcarent
provenance_date: '2026-11-10'
provider_name: Transcarent
provider_slug: transcarent
slug: transcarent-ai-preferences
source_date: '2026-11-10'
source_filename: transcarent-ai-preferences.yml
source_heading: AI Preferences
source_page: https://transcarent.com/terms-of-service
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Transcarent\naid: transcarent\nurl: https://transcarent.com/terms-of-service\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\n  truncated: true\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: allowed\n  text: When we speak to you via telephone, you consent to your call being recorded and used for quality assurance\n    purposes, including processing via AI technologies.\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: unstated\n  text: null\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals:\
  \ false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://transcarent.com\n"
source_yaml_url: https://artifacts.apis.io/transcarent/ai-preferences/transcarent-ai-preferences.yml
stated_fields:
- ai_use
summary_line: 1 quoted statement, read from Transcarent's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Health
- Healthcare
- Digital Health
- Benefits Navigation
- Care Navigation
- Virtual Care
- Artificial Intelligence
- Health Benefits
---
