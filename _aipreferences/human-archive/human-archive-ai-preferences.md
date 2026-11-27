---
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: unstated
    text: null
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: conditional
    text: the app also sends a small number of still frames (about one per minute, while you record) to an automated AI service
  signals:
    ai_txt_url: null
    aipref_header: null
    content_signals: null
    llms_txt_url: null
    x-probed: https://www.humanarchive.ai
  train_ai:
    stance: allowed
    text: to develop, train, evaluate, and improve machine-learning and robotics models
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Human Archive
provenance_date: '2026-11-09'
provider_name: Human Archive
provider_slug: human-archive
slug: human-archive-ai-preferences
source_date: '2026-11-09'
source_filename: human-archive-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.humanarchive.ai/terms.html
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Human Archive\naid: human-archive\nurl: https://www.humanarchive.ai/terms.html\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: allowed\n  text: to develop, train, evaluate, and improve machine-learning and robotics models\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: conditional\n  text: the app also sends a small number of still frames (about one per minute, while you record) to an automated\n    AI service\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: unstated\n  text: null\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header:\
  \ null\n  content_signals: null\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://www.humanarchive.ai\n"
source_yaml_url: https://artifacts.apis.io/human-archive/ai-preferences/human-archive-ai-preferences.yml
stated_fields:
- train_ai
- ai_use
summary_line: 2 quoted statements, read from Human Archive's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Data
- Artificial Intelligence
- Machine Learning
- Datasets
- Robotics
- Multi-Modal
- Data Labeling
---
