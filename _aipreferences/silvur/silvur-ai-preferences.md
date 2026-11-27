---
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: use any robot, spider, scraper, or other automatic or manual device, process, or means to access or copy the Services;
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
    x-probed: https://silvur.com
  train_ai:
    stance: conditional
    text: We may use Content to provide and maintain the Services, to help develop and improve our Services, comply with applicable law and enforce our policies or any other business purpose.
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Silvur
provenance_date: '2026-11-10'
provider_name: Silvur
provider_slug: silvur
slug: silvur-ai-preferences
source_date: '2026-11-10'
source_filename: silvur-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.silvur.com/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Silvur\naid: silvur\nurl: https://www.silvur.com/terms\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: conditional\n  text: We may use Content to provide and maintain the Services, to help develop and improve our Services, comply\n    with applicable law and enforce our policies or any other business purpose.\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: use any robot, spider, scraper, or other automatic or manual device, process, or means to access or copy\n   \
  \ the Services;\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://silvur.com\n"
source_yaml_url: https://artifacts.apis.io/silvur/ai-preferences/silvur-ai-preferences.yml
stated_fields:
- train_ai
- agent_actions
summary_line: 2 quoted statements, read from Silvur's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Fintech
- Retirement
- Financial Wellness
- Credit Union
- Retirement Planning
- Financial Services
- White Label
- Social Security
- Medicare
---
