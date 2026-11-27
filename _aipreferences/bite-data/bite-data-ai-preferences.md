---
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: Use any robot, spider, or other automatic device, process, or means to access the Application for any purpose, including monitoring or copying any of the material on the Application.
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
    llms_txt_url: https://bitedata.io/llms.txt
    x-probed: https://bitedata.io
  train_ai:
    stance: prohibited
    text: Use BITE Data, Service outputs, or related metadata to develop, train, validate, benchmark, enhance, or operate any competing dataset, model, service, or product
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: BITE Data
provenance_date: '2026-11-09'
provider_name: BITE Data
provider_slug: bite-data
slug: bite-data-ai-preferences
source_date: '2026-11-09'
source_filename: bite-data-ai-preferences.yml
source_heading: AI Preferences
source_page: https://bitedata.io/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: BITE Data\naid: bite-data\nurl: https://bitedata.io/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: Use BITE Data, Service outputs, or related metadata to develop, train, validate, benchmark, enhance, or\n    operate any competing dataset, model, service, or product\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: Use any robot, spider, or other automatic device, process, or means to access the Application for any purpose,\n    including monitoring\
  \ or copying any of the material on the Application.\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://bitedata.io/llms.txt\n  x-probed: https://bitedata.io\n"
source_yaml_url: https://artifacts.apis.io/bite-data/ai-preferences/bite-data-ai-preferences.yml
stated_fields:
- train_ai
- agent_actions
summary_line: 2 quoted statements, read from BITE Data's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Trade Compliance
- Customs
- Tariffs
- HTS Classification
- Export Control
- Sanctions Screening
- Supply Chain
- Risk Management
- Artificial Intelligence
---
