---
claim_count: 3
description: ''
doc:
  agent_actions:
    stance: conditional
    text: Access through API keys issued in your account or through applications you have authorized to connect to the Services is not, by itself, a process that interferes with the Services, provided it complies with these Terms and our technical documentation.
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: conditional
    text: Data that a Connected Application retrieves from the Services is processed by the provider of that application under its own terms and privacy policy.
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: true
    llms_txt_url: https://chatfuel.com/llms.txt
    x-probed: https://chatfuel.com
  train_ai:
    stance: conditional
    text: Prohibition on training machine learning models using Special Data unless explicitly authorized by Customer in writing
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Chatfuel
provenance_date: '2026-11-09'
provider_name: Chatfuel
provider_slug: chatfuel
slug: chatfuel-ai-preferences
source_date: '2026-11-09'
source_filename: chatfuel-ai-preferences.yml
source_heading: AI Preferences
source_page: https://chatfuel.com/files/TermsOfUse.pdf
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Chatfuel\naid: chatfuel\nurl: https://chatfuel.com/files/TermsOfUse.pdf\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\n  truncated: true\ntrain_ai:\n  stance: conditional\n  text: Prohibition on training machine learning models using Special Data unless explicitly authorized by Customer\n    in writing\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: conditional\n  text: Data that a Connected Application retrieves from the Services is processed by the provider of that application\n    under its own terms and privacy policy.\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: conditional\n\
  \  text: Access through API keys issued in your account or through applications you have authorized to connect to\n    the Services is not, by itself, a process that interferes with the Services, provided it complies with these\n    Terms and our technical documentation.\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: true\n  ai_txt_url: null\n  llms_txt_url: https://chatfuel.com/llms.txt\n  x-probed: https://chatfuel.com\n"
source_yaml_url: https://artifacts.apis.io/chatfuel/ai-preferences/chatfuel-ai-preferences.yml
stated_fields:
- train_ai
- ai_use
- agent_actions
summary_line: 3 quoted statements, read from Chatfuel's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Chatbots
- Conversational AI
- Messaging
- Marketing Automation
- Customer Service
- WhatsApp
- Instagram
- Facebook Messenger
- TikTok
- No-Code
- AI Agents
---
