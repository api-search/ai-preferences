---
claim_count: 3
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: use any robot, spider, scraper or other automated means to access, download, aggregate, or copy the Services or any information available therein
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: prohibited
    text: use the Services or any content or information available therein to create, develop or improve any competing products or services or to power, enable or train other artificial intelligence and machine learning models, tools or technologies
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: null
    x-probed: https://mubi.com
  train_ai:
    stance: prohibited
    text: to power, enable or train other artificial intelligence and machine learning models, tools or technologies
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: MUBI
provenance_date: '2026-11-10'
provider_name: MUBI
provider_slug: mubi
slug: mubi-ai-preferences
source_date: '2026-11-10'
source_filename: mubi-ai-preferences.yml
source_heading: AI Preferences
source_page: https://mubi.com/en/terms_of_service
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: MUBI\naid: mubi\nurl: https://mubi.com/en/terms_of_service\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: to power, enable or train other artificial intelligence and machine learning models, tools or technologies\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: prohibited\n  text: use the Services or any content or information available therein to create, develop or improve any competing\n    products or services or to power, enable or train other artificial intelligence and machine learning models,\n    tools or technologies\nagent_onboarding:\n  stance: unstated\n\
  \  text: null\nagent_actions:\n  stance: prohibited\n  text: use any robot, spider, scraper or other automated means to access, download, aggregate, or copy the Services\n    or any information available therein\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://mubi.com\n"
source_yaml_url: https://artifacts.apis.io/mubi/ai-preferences/mubi-ai-preferences.yml
stated_fields:
- train_ai
- ai_use
- agent_actions
summary_line: 3 quoted statements, read from MUBI's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Streaming
- Media
- Entertainment
- Film
- Video-on-Demand
- Subscription
- Distribution
---
