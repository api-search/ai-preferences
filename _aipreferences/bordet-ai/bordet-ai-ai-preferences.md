---
claim_count: 4
description: ''
doc:
  agent_actions:
    stance: conditional
    text: the tool acts under your account and you are responsible for what it reads and posts
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: allowed
    text: The Service sends your inputs to third-party AI model providers to generate responses.
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: https://www.bordet.ai/llms.txt
    x-probed: https://bordet.ai
  train_ai:
    stance: prohibited
    text: We do not use Your Content to train AI models, and we do not allow our providers to do so.
  train_genai:
    stance: prohibited
    text: We do not use Your Content to train AI models, and we do not allow our providers to do so.
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Bordet
provenance_date: '2026-11-09'
provider_name: Bordet
provider_slug: bordet-ai
slug: bordet-ai-ai-preferences
source_date: '2026-11-09'
source_filename: bordet-ai-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.bordet.ai/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Bordet\naid: bordet-ai\nurl: https://www.bordet.ai/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: We do not use Your Content to train AI models, and we do not allow our providers to do so.\ntrain_genai:\n  stance: prohibited\n  text: We do not use Your Content to train AI models, and we do not allow our providers to do so.\nai_use:\n  stance: allowed\n  text: The Service sends your inputs to third-party AI model providers to generate responses.\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: conditional\n  text: the tool acts under your account and\
  \ you are responsible for what it reads and posts\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://www.bordet.ai/llms.txt\n  x-probed: https://bordet.ai\n"
source_yaml_url: https://artifacts.apis.io/bordet-ai/ai-preferences/bordet-ai-ai-preferences.yml
stated_fields:
- train_ai
- train_genai
- ai_use
- agent_actions
summary_line: 4 quoted statements, read from Bordet's own page on 2026-11-09.
synthetic: false
tags:
- Artificial Intelligence
- Collaboration
- Multi-LLM
- Boardroom
- Productivity
- Company
---
