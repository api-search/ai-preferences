---
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: conditional
    text: access or search the Services (or download any data or content contained therein or transmitted thereby) through the use of any engine, software, tool, agent, device or mechanism (including spiders, robots, crawlers or any other similar data mining tools) other than software or features provided by Niantic Spatial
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
    x-probed: https://nianticlabs.com
  train_ai:
    stance: allowed
    text: developing, improving and training Niantic Spatial’s and its affiliates’ technology, products and services, including, without limitation, semantic and geospatial models and other artificial intelligence and machine learning algorithms and models
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Niantic
provenance_date: '2026-11-10'
provider_name: Niantic
provider_slug: niantic
slug: niantic-ai-preferences
source_date: '2026-11-10'
source_filename: niantic-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.nianticspatial.com/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Niantic\naid: niantic\nurl: https://www.nianticspatial.com/terms\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\n  truncated: true\ntrain_ai:\n  stance: allowed\n  text: developing, improving and training Niantic Spatial’s and its affiliates’ technology, products and services,\n    including, without limitation, semantic and geospatial models and other artificial intelligence and machine\n    learning algorithms and models\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: conditional\n  text: access or search\
  \ the Services (or download any data or content contained therein or transmitted thereby)\n    through the use of any engine, software, tool, agent, device or mechanism (including spiders, robots, crawlers\n    or any other similar data mining tools) other than software or features provided by Niantic Spatial\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://nianticlabs.com\n"
source_yaml_url: https://artifacts.apis.io/niantic/ai-preferences/niantic-ai-preferences.yml
stated_fields:
- train_ai
- agent_actions
summary_line: 2 quoted statements, read from Niantic's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Geospatial
- Augmented Reality
- Computer Vision
- Visual Positioning
- Spatial Computing
- SDK
- Physical AI
- Robotics
---
