---
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: (iv) use any automated method to extract data from the Platform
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
    content_signals: true
    llms_txt_url: null
    x-probed: https://www.radixark.ai
  train_ai:
    stance: unstated
    text: null
  train_genai:
    stance: prohibited
    text: RadixArk will not use your content to train any generative AI models.
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: RadixArk
provenance_date: '2026-11-10'
provider_name: RadixArk
provider_slug: radixark
slug: radixark-ai-preferences
source_date: '2026-11-10'
source_filename: radixark-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.radixark.com/tos
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: RadixArk\naid: radixark\nurl: https://www.radixark.com/tos\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: prohibited\n  text: RadixArk will not use your content to train any generative AI models.\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: (iv) use any automated method to extract data from the Platform\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: true\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed:\
  \ https://www.radixark.ai\n"
source_yaml_url: https://artifacts.apis.io/radixark/ai-preferences/radixark-ai-preferences.yml
stated_fields:
- train_genai
- agent_actions
summary_line: 2 quoted statements, read from RadixArk's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Artificial Intelligence
- AI Infrastructure
- Machine Learning
- LLM
- Inference
- Reinforcement Learning
- Open Source
---
