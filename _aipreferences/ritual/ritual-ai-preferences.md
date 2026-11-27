---
claim_count: 3
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: Automates the process of sending or viewing Ritual Content.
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
    llms_txt_url: https://ritual.com/llms.txt
    x-probed: https://www.ritual.com
  train_ai:
    stance: prohibited
    text: to use any portion of the Services to train or otherwise include in large language models, artificial intelligence technologies, or other machine learning tools, products, services, or features
  train_genai:
    stance: prohibited
    text: to use any portion of the Services to train or otherwise include in large language models, artificial intelligence technologies, or other machine learning tools, products, services, or features
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Ritual
provenance_date: '2026-11-10'
provider_name: Ritual
provider_slug: ritual
slug: ritual-ai-preferences
source_date: '2026-11-10'
source_filename: ritual-ai-preferences.yml
source_heading: AI Preferences
source_page: https://ritual.com/pages/terms-of-service
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Ritual\naid: ritual\nurl: https://ritual.com/pages/terms-of-service\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\n  truncated: true\ntrain_ai:\n  stance: prohibited\n  text: to use any portion of the Services to train or otherwise include in large language models, artificial intelligence\n    technologies, or other machine learning tools, products, services, or features\ntrain_genai:\n  stance: prohibited\n  text: to use any portion of the Services to train or otherwise include in large language models, artificial intelligence\n    technologies, or other machine learning tools, products, services, or features\nai_use:\n  stance:\
  \ unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: Automates the process of sending or viewing Ritual Content.\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://ritual.com/llms.txt\n  x-probed: https://www.ritual.com\n"
source_yaml_url: https://artifacts.apis.io/ritual/ai-preferences/ritual-ai-preferences.yml
stated_fields:
- train_ai
- train_genai
- agent_actions
summary_line: 3 quoted statements, read from Ritual's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Consumer
- Health
- Wellness
- Supplements
- Nutrition
- E-Commerce
- Subscription
- Direct to Consumer
---
