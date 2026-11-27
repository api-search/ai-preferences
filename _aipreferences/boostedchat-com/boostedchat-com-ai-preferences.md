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
    text: which enables, among other things, customer relationship management, communication automation, data analysis, and the use of AI-based tools
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: null
    x-probed: https://boostedchat.com
  train_ai:
    stance: conditional
    text: The Client grants the Service Provider a license to use Client Content (including copying, storing, modifying, and processing it) solely to the extent necessary to provide the Services, offer technical support, and ensure the security of the Platform.
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: BoostedChat
provenance_date: '2026-11-09'
provider_name: BoostedChat
provider_slug: boostedchat-com
slug: boostedchat-com-ai-preferences
source_date: '2026-11-09'
source_filename: boostedchat-com-ai-preferences.yml
source_heading: AI Preferences
source_page: https://boostedchat.com/tos/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: BoostedChat\naid: boostedchat-com\nurl: https://boostedchat.com/tos/\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: conditional\n  text: The Client grants the Service Provider a license to use Client Content (including copying, storing, modifying,\n    and processing it) solely to the extent necessary to provide the Services, offer technical support, and ensure\n    the security of the Platform.\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: allowed\n  text: which enables, among other things, customer relationship management, communication automation, data analysis,\n    and the use\
  \ of AI-based tools\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: unstated\n  text: null\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://boostedchat.com\n"
source_yaml_url: https://artifacts.apis.io/boostedchat-com/ai-preferences/boostedchat-com-ai-preferences.yml
stated_fields:
- train_ai
- ai_use
summary_line: 2 quoted statements, read from BoostedChat's own page on 2026-11-09.
synthetic: false
tags:
- Customer Engagement
- Chatbots
- Software-as-a-Service
- Marketing
- E-Commerce
---
