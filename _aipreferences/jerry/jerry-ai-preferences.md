---
claim_count: 3
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: you will not use bots or other automated methods to access the Services, add or download contacts, send or redirect messages, or perform other similar activities through the Services;
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: unstated
    text: Certain Services use artificial intelligence and automated systems, including to answer questions, summarize information, suggest possible causes of vehicle issues, generate estimates, compile property and assessment data, and assist our agents.
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: true
    llms_txt_url: https://jerry.ai/llms.txt
    x-probed: https://jerry.ai
  train_ai:
    stance: prohibited
    text: you will not use the Services, or any output of the Services, to train, fine-tune, or otherwise develop any machine learning or artificial intelligence model;
  train_genai:
    stance: prohibited
    text: You may not use the Services to develop, train or improve any competing artificial intelligence system
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Jerry
provenance_date: '2026-11-09'
provider_name: Jerry
provider_slug: jerry
slug: jerry-ai-preferences
source_date: '2026-11-09'
source_filename: jerry-ai-preferences.yml
source_heading: AI Preferences
source_page: https://jerry.ai/terms-of-use/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Jerry\naid: jerry\nurl: https://jerry.ai/terms-of-use/\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\n  truncated: true\ntrain_ai:\n  stance: prohibited\n  text: you will not use the Services, or any output of the Services, to train, fine-tune, or otherwise develop\n    any machine learning or artificial intelligence model;\ntrain_genai:\n  stance: prohibited\n  text: You may not use the Services to develop, train or improve any competing artificial intelligence system\nai_use:\n  stance: unstated\n  text: Certain Services use artificial intelligence and automated systems, including to answer questions, summarize\n    information,\
  \ suggest possible causes of vehicle issues, generate estimates, compile property and assessment\n    data, and assist our agents.\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: you will not use bots or other automated methods to access the Services, add or download contacts, send\n    or redirect messages, or perform other similar activities through the Services;\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: true\n  ai_txt_url: null\n  llms_txt_url: https://jerry.ai/llms.txt\n  x-probed: https://jerry.ai\n"
source_yaml_url: https://artifacts.apis.io/jerry/ai-preferences/jerry-ai-preferences.yml
stated_fields:
- train_ai
- train_genai
- agent_actions
summary_line: 3 quoted statements, read from Jerry's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Insurance
- Insurtech
- Auto Insurance
- Insurance Broker
- Automotive
- Consumer Finance
- Lending
- Telematics
- Mobile App
- Artificial Intelligence
---
