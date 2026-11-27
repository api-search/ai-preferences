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
    stance: allowed
    text: To the extent AI Functionality is included in the Platform ordered by You, or You enable the use of any AI Functionality in the Platform, the following terms shall apply to the use of such AI Functionality
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: null
    x-probed: https://flower.ai
  train_ai:
    stance: conditional
    text: Any AI Input may, depending on the type of AI Functionality, be used by us or an AI Subprocessor for model training and improvement, subject to applicable opt-out rights provided by us or such AI Subprocessor.
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Flower
provenance_date: '2026-11-09'
provider_name: Flower
provider_slug: flower
slug: flower-ai-preferences
source_date: '2026-11-09'
source_filename: flower-ai-preferences.yml
source_heading: AI Preferences
source_page: https://flower.ai/legal/terms-of-service
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Flower\naid: flower\nurl: https://flower.ai/legal/terms-of-service\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: conditional\n  text: Any AI Input may, depending on the type of AI Functionality, be used by us or an AI Subprocessor for model\n    training and improvement, subject to applicable opt-out rights provided by us or such AI Subprocessor.\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: allowed\n  text: To the extent AI Functionality is included in the Platform ordered by You, or You enable the use of any\n    AI Functionality in the Platform, the following terms shall apply to\
  \ the use of such AI Functionality\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: unstated\n  text: null\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://flower.ai\n"
source_yaml_url: https://artifacts.apis.io/flower/ai-preferences/flower-ai-preferences.yml
stated_fields:
- train_ai
- ai_use
summary_line: 2 quoted statements, read from Flower's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Federated Learning
- Federated AI
- Machine Learning
- Artificial Intelligence
- Privacy
- SDK
- On-Device AI
- Confidential Computing
- Open Source
---
