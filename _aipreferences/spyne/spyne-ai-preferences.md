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
    stance: unstated
    text: null
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: https://www.spyne.ai/llms.txt
    x-probed: https://www.spyne.ai
  train_ai:
    stance: conditional
    text: Spyne may use anonymized and aggregated data derived from Customer Data to train, improve, and optimize its AI models, provided such data does not identify Customer or any individual.
  train_genai:
    stance: conditional
    text: Spyne will not use Customer Data to train general-purpose models that are made available to third parties without Customer's prior written consent.
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Spyne
provenance_date: '2026-11-10'
provider_name: Spyne
provider_slug: spyne
slug: spyne-ai-preferences
source_date: '2026-11-10'
source_filename: spyne-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.spyne.ai/terms-service
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Spyne\naid: spyne\nurl: https://www.spyne.ai/terms-service\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: conditional\n  text: Spyne may use anonymized and aggregated data derived from Customer Data to train, improve, and optimize\n    its AI models, provided such data does not identify Customer or any individual.\ntrain_genai:\n  stance: conditional\n  text: Spyne will not use Customer Data to train general-purpose models that are made available to third parties\n    without Customer's prior written consent.\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\n\
  agent_actions:\n  stance: unstated\n  text: null\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://www.spyne.ai/llms.txt\n  x-probed: https://www.spyne.ai\n"
source_yaml_url: https://artifacts.apis.io/spyne/ai-preferences/spyne-ai-preferences.yml
stated_fields:
- train_ai
- train_genai
summary_line: 2 quoted statements, read from Spyne's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Artificial Intelligence
- Automotive
- Image
- Video
- Computer Vision
- Machine Learning
- Dealership
- Media Processing
- Webhook
---
