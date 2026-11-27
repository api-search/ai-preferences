---
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: Make any automated use of Company Properties, or take any action that imposes or may impose (in Company’s sole discretion) an unreasonable or disproportionately large load on the infrastructure for Company Properties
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
    x-probed: https://cogniac.ai
  train_ai:
    stance: conditional
    text: Company may only use Your Content to provide and improve the Service; provided that Company shall not be restricted in any manner from its use of any learning resulting from its access to and use of the Your Content nor its use thereof on an aggregated and anonymized basis, to provide, improve and market the Company Properties, including to build Trained Models.
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Cogniac
provenance_date: '2026-11-09'
provider_name: Cogniac
provider_slug: cogniac
slug: cogniac-ai-preferences
source_date: '2026-11-09'
source_filename: cogniac-ai-preferences.yml
source_heading: AI Preferences
source_page: https://cogniac.ai/terms-of-service/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Cogniac\naid: cogniac\nurl: https://cogniac.ai/terms-of-service/\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: conditional\n  text: Company may only use Your Content to provide and improve the Service; provided that Company shall not be\n    restricted in any manner from its use of any learning resulting from its access to and use of the Your Content\n    nor its use thereof on an aggregated and anonymized basis, to provide, improve and market the Company Properties,\n    including to build Trained Models.\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n\
  \  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: Make any automated use of Company Properties, or take any action that imposes or may impose (in Company’s\n    sole discretion) an unreasonable or disproportionately large load on the infrastructure for Company Properties\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://cogniac.ai\n"
source_yaml_url: https://artifacts.apis.io/cogniac/ai-preferences/cogniac-ai-preferences.yml
stated_fields:
- train_ai
- agent_actions
summary_line: 2 quoted statements, read from Cogniac's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Computer Vision
- Artificial Intelligence
- Machine Learning
- Visual Inspection
- Defect Detection
- Edge AI
- Manufacturing
- Industrial IoT
- MLOps
---
