---
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: develop, support or use software, devices, scripts, robots, crawlers, browser plugins, add‑ons or other automated means or processes to scrape, extract, exfiltrate, harvest or otherwise copy data, content or other information from the App or its services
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
    llms_txt_url: https://pingo.ai/llms.txt
    x-probed: https://pingo.ai
  train_ai:
    stance: conditional
    text: in de‑identified, aggregated or otherwise processed form, to develop, train, test and improve our artificial intelligence models, algorithms and language‑learning services
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Pingo AI
provenance_date: '2026-11-10'
provider_name: Pingo AI
provider_slug: pingo
slug: pingo-ai-preferences
source_date: '2026-11-10'
source_filename: pingo-ai-preferences.yml
source_heading: AI Preferences
source_page: https://pingo.ai/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Pingo AI\naid: pingo\nurl: https://pingo.ai/terms\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: conditional\n  text: in de‑identified, aggregated or otherwise processed form, to develop, train, test and improve our artificial\n    intelligence models, algorithms and language‑learning services\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: develop, support or use software, devices, scripts, robots, crawlers, browser plugins, add‑ons or other\n    automated means\
  \ or processes to scrape, extract, exfiltrate, harvest or otherwise copy data, content or other\n    information from the App or its services\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: true\n  ai_txt_url: null\n  llms_txt_url: https://pingo.ai/llms.txt\n  x-probed: https://pingo.ai\n"
source_yaml_url: https://artifacts.apis.io/pingo/ai-preferences/pingo-ai-preferences.yml
stated_fields:
- train_ai
- agent_actions
summary_line: 2 quoted statements, read from Pingo AI's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Artificial Intelligence
- Language Learning
- Education
- Conversational AI
- Mobile App
- EdTech
---
