---
claim_count: 4
description: ''
doc:
  agent_actions:
    stance: conditional
    text: Once authorized, automated API requests, integrations, and agent workflows are permitted.
  agent_onboarding:
    stance: conditional
    text: An authorized human must establish the Account and accept these Terms.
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
    llms_txt_url: https://uthana.com/llms.txt
    x-probed: https://uthana.com
  train_ai:
    stance: conditional
    text: Unless a separate written agreement with Uthana provides otherwise, you grant Uthana a worldwide, nonexclusive, royalty-free license to use eligible Customer Inputs and Customer Outputs to develop, train, fine-tune, validate, test, evaluate, and improve Uthana’s current and future machine-learning models
  train_genai:
    stance: conditional
    text: Without a separate written agreement with Uthana, you may not use the Services or Customer Outputs to develop, train, fine-tune, or distill animation-generation, motion-generation, motion-extraction, or other models intended to reproduce or substitute for Uthana’s motion-generation or motion-processing capabilities.
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Uthana
provenance_date: '2026-11-10'
provider_name: Uthana
provider_slug: uthana
slug: uthana-ai-preferences
source_date: '2026-11-10'
source_filename: uthana-ai-preferences.yml
source_heading: AI Preferences
source_page: https://uthana.com/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Uthana\naid: uthana\nurl: https://uthana.com/terms\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: conditional\n  text: Unless a separate written agreement with Uthana provides otherwise, you grant Uthana a worldwide, nonexclusive,\n    royalty-free license to use eligible Customer Inputs and Customer Outputs to develop, train, fine-tune, validate,\n    test, evaluate, and improve Uthana’s current and future machine-learning models\ntrain_genai:\n  stance: conditional\n  text: Without a separate written agreement with Uthana, you may not use the Services or Customer Outputs to develop,\n    train, fine-tune,\
  \ or distill animation-generation, motion-generation, motion-extraction, or other models intended\n    to reproduce or substitute for Uthana’s motion-generation or motion-processing capabilities.\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: conditional\n  text: An authorized human must establish the Account and accept these Terms.\nagent_actions:\n  stance: conditional\n  text: Once authorized, automated API requests, integrations, and agent workflows are permitted.\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://uthana.com/llms.txt\n  x-probed: https://uthana.com\n"
source_yaml_url: https://artifacts.apis.io/uthana/ai-preferences/uthana-ai-preferences.yml
stated_fields:
- train_ai
- train_genai
- agent_onboarding
- agent_actions
summary_line: 4 quoted statements, read from Uthana's own page on 2026-11-10.
synthetic: false
tags:
- Animation
- 3D Characters
- Generative AI
- Motion Capture
- Gaming
- Robotics
- Foundation Models
- GraphQL
---
