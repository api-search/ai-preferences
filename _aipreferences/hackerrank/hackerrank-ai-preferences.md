---
claim_count: 2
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
    text: this license includes the right of HackerRank to process your Content using AI Features (as defined in above) and other automated systems
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: https://www.hackerrank.com/llms.txt
    x-probed: https://www.hackerrank.com
  train_ai:
    stance: conditional
    text: this license includes the right of HackerRank to use, and to permit third parties to use, your Content for the purpose of training, developing, or testing artificial intelligence, machine learning models, or similar models or technologies.
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: HackerRank
provenance_date: '2026-11-09'
provider_name: HackerRank
provider_slug: hackerrank
slug: hackerrank-ai-preferences
source_date: '2026-11-09'
source_filename: hackerrank-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.hackerrank.com/about-us/terms-of-service
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: HackerRank\naid: hackerrank\nurl: https://www.hackerrank.com/about-us/terms-of-service\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: conditional\n  text: this license includes the right of HackerRank to use, and to permit third parties to use, your Content for\n    the purpose of training, developing, or testing artificial intelligence, machine learning models, or similar\n    models or technologies.\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: allowed\n  text: this license includes the right of HackerRank to process your Content using AI Features (as defined in above)\n    and other\
  \ automated systems\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: unstated\n  text: null\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://www.hackerrank.com/llms.txt\n  x-probed: https://www.hackerrank.com\n"
source_yaml_url: https://artifacts.apis.io/hackerrank/ai-preferences/hackerrank-ai-preferences.yml
stated_fields:
- train_ai
- ai_use
summary_line: 2 quoted statements, read from HackerRank's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Developer Skills
- Technical Hiring
- Coding Assessment
- Recruiting
- Interviewing
- Education
- Developer Tools
---
