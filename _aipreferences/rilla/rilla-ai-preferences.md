---
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: scrape, crawl, data-mine, or use any robot, script, or other automated means to access the Services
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
    x-probed: https://www.rilla.com
  train_ai:
    stance: prohibited
    text: use the Services or any Rilla Materials to design, develop, create, train, or improve any software, product, service, documentation, or machine learning model that is similar to or competitive with the Services
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Rilla
provenance_date: '2026-11-10'
provider_name: Rilla
provider_slug: rilla
slug: rilla-ai-preferences
source_date: '2026-11-10'
source_filename: rilla-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.rilla.com/terms-and-conditions
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Rilla\naid: rilla\nurl: https://www.rilla.com/terms-and-conditions\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: use the Services or any Rilla Materials to design, develop, create, train, or improve any software, product,\n    service, documentation, or machine learning model that is similar to or competitive with the Services\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: scrape, crawl, data-mine, or use any robot, script, or other automated\
  \ means to access the Services\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://www.rilla.com\n"
source_yaml_url: https://artifacts.apis.io/rilla/ai-preferences/rilla-ai-preferences.yml
stated_fields:
- train_ai
- agent_actions
summary_line: 2 quoted statements, read from Rilla's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Artificial Intelligence
- Conversation Intelligence
- Sales
- Coaching
- Sales Enablement
- Speech Analytics
- Machine Learning
---
