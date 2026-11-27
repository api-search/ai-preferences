---
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: WordWare does not permit users to create chatbots.
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: conditional
    text: Refrain from using LLMs for generating misleading information, deepfakes, or any content that can be harmful or deceitful.
  signals:
    ai_txt_url: null
    aipref_header: null
    content_signals: null
    llms_txt_url: null
    x-probed: https://wordware.ai
  train_ai:
    stance: unstated
    text: null
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Wordware
provenance_date: '2026-11-10'
provider_name: Wordware
provider_slug: wordware
slug: wordware-ai-preferences
source_date: '2026-11-10'
source_filename: wordware-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.wordware.ai/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Wordware\naid: wordware\nurl: https://www.wordware.ai/terms\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: conditional\n  text: Refrain from using LLMs for generating misleading information, deepfakes, or any content that can be harmful\n    or deceitful.\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: WordWare does not permit users to create chatbots.\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: null\n  content_signals: null\n \
  \ ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://wordware.ai\n"
source_yaml_url: https://artifacts.apis.io/wordware/ai-preferences/wordware-ai-preferences.yml
stated_fields:
- ai_use
- agent_actions
summary_line: 2 quoted statements, read from Wordware's own page on 2026-11-10.
synthetic: false
tags:
- Artificial Intelligence
- AI Agents
- LLM
- Prompt Engineering
- Workflow Automation
- No-Code
- Company
---
