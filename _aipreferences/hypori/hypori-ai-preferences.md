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
    stance: unstated
    text: null
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: https://www.hypori.com/llms.txt
    x-probed: https://www.hypori.com
  train_ai:
    stance: conditional
    text: Hypori will not use your content to train or improve generalized AI or machine learning models without your organization’s prior written consent.
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Hypori
provenance_date: '2026-11-09'
provider_name: Hypori
provider_slug: hypori
slug: hypori-ai-preferences
source_date: '2026-11-09'
source_filename: hypori-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.hypori.com/legal/terms-of-service
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Hypori\naid: hypori\nurl: https://www.hypori.com/legal/terms-of-service\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: conditional\n  text: Hypori will not use your content to train or improve generalized AI or machine learning models without your\n    organization’s prior written consent.\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: unstated\n  text: null\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url:\
  \ null\n  llms_txt_url: https://www.hypori.com/llms.txt\n  x-probed: https://www.hypori.com\n"
source_yaml_url: https://artifacts.apis.io/hypori/ai-preferences/hypori-ai-preferences.yml
stated_fields:
- train_ai
summary_line: 1 quoted statement, read from Hypori's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Security
- Mobile
- Virtualization
- Zero Trust
- BYOD
- Government
- Defense
- Compliance
- Identity
- Software-as-a-Service
---
