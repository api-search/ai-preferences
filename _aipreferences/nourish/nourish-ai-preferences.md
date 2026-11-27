---
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: use any robot, spider, or other automatic device, process, or means to access the Services for any purpose, including monitoring or copying any of the material on the Services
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
    llms_txt_url: https://www.nourish.com/llms.txt
    x-probed: https://www.nourish.com
  train_ai:
    stance: prohibited
    text: use the Services, including any content on the Site, in combination with artificial intelligence, including to train an algorithm, machine learning tool, or other artificial intelligence technology
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Nourish
provenance_date: '2026-11-10'
provider_name: Nourish
provider_slug: nourish
slug: nourish-ai-preferences
source_date: '2026-11-10'
source_filename: nourish-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.nourish.com/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Nourish\naid: nourish\nurl: https://www.nourish.com/terms\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: use the Services, including any content on the Site, in combination with artificial intelligence, including\n    to train an algorithm, machine learning tool, or other artificial intelligence technology\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: use any robot, spider, or other automatic device, process, or means to access the Services for\
  \ any purpose,\n    including monitoring or copying any of the material on the Services\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: true\n  ai_txt_url: null\n  llms_txt_url: https://www.nourish.com/llms.txt\n  x-probed: https://www.nourish.com\n"
source_yaml_url: https://artifacts.apis.io/nourish/ai-preferences/nourish-ai-preferences.yml
stated_fields:
- train_ai
- agent_actions
summary_line: 2 quoted statements, read from Nourish's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Healthcare
- Nutrition
- Dietitian
- Telehealth
- Digital Health
- Insurance
- Wellness
---
