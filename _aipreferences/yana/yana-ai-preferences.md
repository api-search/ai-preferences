---
claim_count: 3
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: You agree and undertake not to attempt to damage, deny service to, hack, crack, reverse engineer or interfere with the Platform in any way.
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: allowed
    text: Yana uses Artificial Intelligence systems provided by third parties to facilitate your conversational interactions, generate content and, in general, provide you with a better user experience.
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: https://yana.ai/llms.txt
    x-probed: https://yana.ai
  train_ai:
    stance: prohibited
    text: Not to use the Service or any product to develop or train any AI or machine learning model
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Yana
provenance_date: '2026-11-10'
provider_name: Yana
provider_slug: yana
slug: yana-ai-preferences
source_date: '2026-11-10'
source_filename: yana-ai-preferences.yml
source_heading: AI Preferences
source_page: https://yana.ai/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Yana\naid: yana\nurl: https://yana.ai/terms\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: Not to use the Service or any product to develop or train any AI or machine learning model\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: allowed\n  text: Yana uses Artificial Intelligence systems provided by third parties to facilitate your conversational interactions,\n    generate content and, in general, provide you with a better user experience.\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: You agree and undertake not\
  \ to attempt to damage, deny service to, hack, crack, reverse engineer or interfere\n    with the Platform in any way.\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://yana.ai/llms.txt\n  x-probed: https://yana.ai\n"
source_yaml_url: https://artifacts.apis.io/yana/ai-preferences/yana-ai-preferences.yml
stated_fields:
- train_ai
- ai_use
- agent_actions
summary_line: 3 quoted statements, read from Yana's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Mental Health
- Emotional Wellness
- AI Companion
- Chatbots
- Mobile App
- Consumer
---
