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
    llms_txt_url: null
    x-probed: https://instanda.com
  train_ai:
    stance: prohibited
    text: Instanda shall not use any Customer Data to enhance third-party artificial intelligence models.
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: INSTANDA
provenance_date: '2026-11-09'
provider_name: INSTANDA
provider_slug: instanda
slug: instanda-ai-preferences
source_date: '2026-11-09'
source_filename: instanda-ai-preferences.yml
source_heading: AI Preferences
source_page: https://instanda.com/terms-and-conditions
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: INSTANDA\naid: instanda\nurl: https://instanda.com/terms-and-conditions\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: Instanda shall not use any Customer Data to enhance third-party artificial intelligence models.\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: unstated\n  text: null\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://instanda.com\n"
source_yaml_url: https://artifacts.apis.io/instanda/ai-preferences/instanda-ai-preferences.yml
stated_fields:
- train_ai
summary_line: 1 quoted statement, read from INSTANDA's own page on 2026-11-09.
synthetic: false
tags:
- Insurance
- United Kingdom
- Insurtech
- Policy Administration
- Underwriting
- Claims
- Property and Casualty
- Life Insurance
- Health Insurance
- Digital Distribution
- No-Code
- Core Systems
- MGA
- Brokerage
- Webhook
- Microsoft Azure
- Embedded Insurance
---
