---
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: use any robot, spider, scraper, off-line reader, data mining tool, data gathering or extraction tool, or any other automated means to access the Service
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
    aipref_header: null
    content_signals: null
    llms_txt_url: null
    x-probed: https://velvetlab.ai
  train_ai:
    stance: allowed
    text: (c) to use Task Submissions to train artificial intelligence and machine learning models
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Velvet
provenance_date: '2026-11-10'
provider_name: Velvet
provider_slug: velvet
slug: velvet-ai-preferences
source_date: '2026-11-10'
source_filename: velvet-ai-preferences.yml
source_heading: AI Preferences
source_page: https://velvetlab.ai/terms.html
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Velvet\naid: velvet\nurl: https://velvetlab.ai/terms.html\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\n  truncated: true\ntrain_ai:\n  stance: allowed\n  text: (c) to use Task Submissions to train artificial intelligence and machine learning models\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: use any robot, spider, scraper, off-line reader, data mining tool, data gathering or extraction tool, or\n    any other automated means to access the Service\nagent_purchases:\n  stance: unstated\n\
  \  text: null\nsignals:\n  aipref_header: null\n  content_signals: null\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://velvetlab.ai\n"
source_yaml_url: https://artifacts.apis.io/velvet/ai-preferences/velvet-ai-preferences.yml
stated_fields:
- train_ai
- agent_actions
summary_line: 2 quoted statements, read from Velvet's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Artificial Intelligence
- Multimodal AI
- Machine Learning
- Datasets
- Model Evaluation
- Video
- World Models
- Y Combinator
---
