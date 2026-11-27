---
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: Use spiders, bots, scrapers, crawlers, or similar mining, gathering, or extraction tools or techniques (whether automated, programmed, or manual) to access, acquire, analyze, copy, monitor, or make submissions through any portion of the Services.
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
    x-probed: https://www.abathhouse.com
  train_ai:
    stance: prohibited
    text: Use the Services or any related data for the purposes of training or development of artificial intelligence technologies or machine learning models.
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Bathhouse
provenance_date: '2026-11-09'
provider_name: Bathhouse
provider_slug: bathhouse
slug: bathhouse-ai-preferences
source_date: '2026-11-09'
source_filename: bathhouse-ai-preferences.yml
source_heading: AI Preferences
source_page: https://bathhouse.com/terms-of-service
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Bathhouse\naid: bathhouse\nurl: https://bathhouse.com/terms-of-service\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: Use the Services or any related data for the purposes of training or development of artificial intelligence\n    technologies or machine learning models.\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: Use spiders, bots, scrapers, crawlers, or similar mining, gathering, or extraction tools or techniques (whether\n    automated,\
  \ programmed, or manual) to access, acquire, analyze, copy, monitor, or make submissions through any\n    portion of the Services.\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://www.abathhouse.com\n"
source_yaml_url: https://artifacts.apis.io/bathhouse/ai-preferences/bathhouse-ai-preferences.yml
stated_fields:
- train_ai
- agent_actions
summary_line: 2 quoted statements, read from Bathhouse's own page on 2026-11-09.
synthetic: false
tags:
- Wellness
- Spa
- Sauna
- Membership
- Health
---
