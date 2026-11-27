---
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: You may not use any scraper, crawler, spider, robot, or other automated or AI-powered technology, AI Tools, or means of any kind to access or copy data on the Services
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
    x-probed: https://ostro.veeva.com
  train_ai:
    stance: prohibited
    text: utilize Content for model or other product or service development or training purposes
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Ostro
provenance_date: '2026-11-10'
provider_name: Ostro
provider_slug: ostro
slug: ostro-ai-preferences
source_date: '2026-11-10'
source_filename: ostro-ai-preferences.yml
source_heading: AI Preferences
source_page: https://ostro.veeva.com/terms-of-use/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Ostro\naid: ostro\nurl: https://ostro.veeva.com/terms-of-use/\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: utilize Content for model or other product or service development or training purposes\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: You may not use any scraper, crawler, spider, robot, or other automated or AI-powered technology, AI Tools,\n    or means of any kind to access or copy data on the Services\nagent_purchases:\n  stance: unstated\n\
  \  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://ostro.veeva.com\n"
source_yaml_url: https://artifacts.apis.io/ostro/ai-preferences/ostro-ai-preferences.yml
stated_fields:
- train_ai
- agent_actions
summary_line: 2 quoted statements, read from Ostro's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Life Sciences
- Pharmaceuticals
- Healthcare
- Artificial Intelligence
- Conversational AI
- Patient Engagement
- Marketing
- Software-as-a-Service
---
