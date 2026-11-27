---
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: Attempt to access or search the Services or Content or download Content from the Services through the use of any engine, software, tool, agent, device or mechanism (including spiders, robots, crawlers, data mining tools or the like) other than the software and/or search agents provided by the Company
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
    llms_txt_url: https://fsbo.com/llms.txt
    x-probed: https://fsbo.com
  train_ai:
    stance: prohibited
    text: Use any data, content, or information from the Services to train, develop, or improve any machine learning models, artificial intelligence (AI) systems, or algorithms without the Company's express prior written consent
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: FSBO.com
provenance_date: '2026-11-09'
provider_name: FSBO.com
provider_slug: fsbo-com
slug: fsbo-com-ai-preferences
source_date: '2026-11-09'
source_filename: fsbo-com-ai-preferences.yml
source_heading: AI Preferences
source_page: https://fsbo.com/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: FSBO.com\naid: fsbo-com\nurl: https://fsbo.com/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: Use any data, content, or information from the Services to train, develop, or improve any machine learning\n    models, artificial intelligence (AI) systems, or algorithms without the Company's express prior written consent\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: Attempt to access or search the Services or Content or download Content from\
  \ the Services through the use\n    of any engine, software, tool, agent, device or mechanism (including spiders, robots, crawlers, data mining\n    tools or the like) other than the software and/or search agents provided by the Company\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://fsbo.com/llms.txt\n  x-probed: https://fsbo.com\n"
source_yaml_url: https://artifacts.apis.io/fsbo-com/ai-preferences/fsbo-com-ai-preferences.yml
stated_fields:
- train_ai
- agent_actions
summary_line: 2 quoted statements, read from FSBO.com's own page on 2026-11-09.
synthetic: false
tags:
- Real Estate
- Marketplace
- Software-as-a-Service
- Home Selling
- FSBO
---
