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
    aipref_header: null
    content_signals: null
    llms_txt_url: null
    x-probed: https://belvedir.ai
  train_ai:
    stance: prohibited
    text: We do not use Customer Data to train our own or third-party foundation models, and our agreements with model providers exclude your data from their training, unless you explicitly opt in.
  train_genai:
    stance: prohibited
    text: We do not use Customer Data to train our own or third-party foundation models, and our agreements with model providers exclude your data from their training, unless you explicitly opt in.
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Belvedir
provenance_date: '2026-11-09'
provider_name: Belvedir
provider_slug: belvedir
slug: belvedir-ai-preferences
source_date: '2026-11-09'
source_filename: belvedir-ai-preferences.yml
source_heading: AI Preferences
source_page: https://belvedir.ai/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Belvedir\naid: belvedir\nurl: https://belvedir.ai/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: We do not use Customer Data to train our own or third-party foundation models, and our agreements with model\n    providers exclude your data from their training, unless you explicitly opt in.\ntrain_genai:\n  stance: prohibited\n  text: We do not use Customer Data to train our own or third-party foundation models, and our agreements with model\n    providers exclude your data from their training, unless you explicitly opt in.\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n\
  \  stance: unstated\n  text: null\nagent_actions:\n  stance: unstated\n  text: null\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: null\n  content_signals: null\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://belvedir.ai\n"
source_yaml_url: https://artifacts.apis.io/belvedir/ai-preferences/belvedir-ai-preferences.yml
stated_fields:
- train_ai
- train_genai
summary_line: 2 quoted statements, read from Belvedir's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Artificial Intelligence
- Machine Learning
- Reinforcement Learning
- Private AI
- Fine-Tuning
- LLM
- Agents
- Model Hosting
---
