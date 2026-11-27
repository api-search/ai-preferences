---
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: You are expressly prohibited from any use of data mining, robots, scraping, or similar data gathering and extraction tools in your use of the Houzz Platform.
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
    x-probed: https://houzz.com
  train_ai:
    stance: prohibited
    text: use of Our Content and Materials, and use of content posted to the Houzz Platform by our users, in connection with the development of any software program, including, but not limited to, training a machine learning, artificial intelligence, or other automated tools system, without our permission.
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Houzz
provenance_date: '2026-11-09'
provider_name: Houzz
provider_slug: houzz
slug: houzz-ai-preferences
source_date: '2026-11-09'
source_filename: houzz-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.houzz.com/termsOfUse
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Houzz\naid: houzz\nurl: https://www.houzz.com/termsOfUse\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\n  truncated: true\ntrain_ai:\n  stance: prohibited\n  text: use of Our Content and Materials, and use of content posted to the Houzz Platform by our users, in connection\n    with the development of any software program, including, but not limited to, training a machine learning, artificial\n    intelligence, or other automated tools system, without our permission.\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n\
  \  stance: prohibited\n  text: You are expressly prohibited from any use of data mining, robots, scraping, or similar data gathering and\n    extraction tools in your use of the Houzz Platform.\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://houzz.com\n"
source_yaml_url: https://artifacts.apis.io/houzz/ai-preferences/houzz-ai-preferences.yml
stated_fields:
- train_ai
- agent_actions
summary_line: 2 quoted statements, read from Houzz's own page on 2026-11-09.
synthetic: false
tags:
- Company
- E-Commerce
- Marketplace
- Home Improvement
- Interior Design
- Home Renovation
- Furniture
- Software-as-a-Service
---
