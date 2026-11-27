---
claim_count: 4
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: Use any robot, spider, scraper, off-line reader, data mining tool, data gathering or extraction tool, or any other automated means to access the Services in a manner that sends more request messages to the servers running the Services than a human can reasonably produce
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: allowed
    text: The Services allow you to use, host, access, fine-tune and evaluate the performance of AI model(s)
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: null
    x-probed: https://thinkingmachines.ai
  train_ai:
    stance: prohibited
    text: For clarity, the foregoing means, and we hereby commit to you, that we will not use, copy or share any of your Customer Content (including your Customer Datasets) to develop or improve our technologies. For instance, we will not use your Customer Content for model training or fine-tuning.
  train_genai:
    stance: prohibited
    text: we will not use your Customer Content for model training or fine-tuning.
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Thinking Machines
provenance_date: '2026-11-10'
provider_name: Thinking Machines
provider_slug: thinking-machines
slug: thinking-machines-ai-preferences
source_date: '2026-11-10'
source_filename: thinking-machines-ai-preferences.yml
source_heading: AI Preferences
source_page: https://thinkingmachines.ai/legal/terms/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Thinking Machines\naid: thinking-machines\nurl: https://thinkingmachines.ai/legal/terms/\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: For clarity, the foregoing means, and we hereby commit to you, that we will not use, copy or share any of\n    your Customer Content (including your Customer Datasets) to develop or improve our technologies. For instance,\n    we will not use your Customer Content for model training or fine-tuning.\ntrain_genai:\n  stance: prohibited\n  text: we will not use your Customer Content for model training or fine-tuning.\nai_use:\n  stance: allowed\n  text:\
  \ The Services allow you to use, host, access, fine-tune and evaluate the performance of AI model(s)\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: Use any robot, spider, scraper, off-line reader, data mining tool, data gathering or extraction tool, or\n    any other automated means to access the Services in a manner that sends more request messages to the servers\n    running the Services than a human can reasonably produce\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://thinkingmachines.ai\n"
source_yaml_url: https://artifacts.apis.io/thinking-machines/ai-preferences/thinking-machines-ai-preferences.yml
stated_fields:
- train_ai
- train_genai
- ai_use
- agent_actions
summary_line: 4 quoted statements, read from Thinking Machines's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Artificial Intelligence
- Machine Learning
- Fine-Tuning
- LLM
- Model Training
- Developer Tools
- Foundation Models
- Reinforcement Learning
---
