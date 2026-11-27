---
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: You will not use any robot, spider, scraper, or other automated means to access the Site for any purpose without Navan’s express written permission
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
    x-probed: https://tripactions.com
  train_ai:
    stance: prohibited
    text: nor use the Site in connection with the training of machine learning or a neural network, deep learning or artificial intelligence system or software.
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Navan
provenance_date: '2026-11-10'
provider_name: Navan
provider_slug: tripactions-com
slug: tripactions-com-ai-preferences
source_date: '2026-11-10'
source_filename: tripactions-com-ai-preferences.yml
source_heading: AI Preferences
source_page: https://navan.com/terms-of-use
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Navan\naid: tripactions-com\nurl: https://navan.com/terms-of-use\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: nor use the Site in connection with the training of machine learning or a neural network, deep learning\n    or artificial intelligence system or software.\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: You will not use any robot, spider, scraper, or other automated means to access the Site for any purpose\n    without Navan’s express\
  \ written permission\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://tripactions.com\n"
source_yaml_url: https://artifacts.apis.io/tripactions-com/ai-preferences/tripactions-com-ai-preferences.yml
stated_fields:
- train_ai
- agent_actions
summary_line: 2 quoted statements, read from Navan's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Travel
- Expense Management
- Software-as-a-Service
- Corporate
---
