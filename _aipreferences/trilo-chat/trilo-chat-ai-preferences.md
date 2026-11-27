---
claim_count: 3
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
    text: The Service includes AI coworker features that use third-party artificial intelligence services, including Anthropic, Google, and OpenAI (accessed through OpenRouter), to generate responses and assist with tasks.
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: https://trilo.chat/llms.txt
    x-probed: https://trilo.chat
  train_ai:
    stance: prohibited
    text: Your data is not used to train AI models. It is processed solely to generate responses to your requests.
  train_genai:
    stance: prohibited
    text: Your data is not used to train AI models. It is processed solely to generate responses to your requests.
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: trilo-chat
provenance_date: '2026-11-10'
provider_name: trilo-chat
provider_slug: trilo-chat
slug: trilo-chat-ai-preferences
source_date: '2026-11-10'
source_filename: trilo-chat-ai-preferences.yml
source_heading: AI Preferences
source_page: https://trilo.chat/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: trilo-chat\naid: trilo-chat\nurl: https://trilo.chat/terms\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: Your data is not used to train AI models. It is processed solely to generate responses to your requests.\ntrain_genai:\n  stance: prohibited\n  text: Your data is not used to train AI models. It is processed solely to generate responses to your requests.\nai_use:\n  stance: allowed\n  text: The Service includes AI coworker features that use third-party artificial intelligence services, including\n    Anthropic, Google, and OpenAI (accessed through OpenRouter), to generate responses\
  \ and assist with tasks.\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: unstated\n  text: null\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://trilo.chat/llms.txt\n  x-probed: https://trilo.chat\n"
source_yaml_url: https://artifacts.apis.io/trilo-chat/ai-preferences/trilo-chat-ai-preferences.yml
stated_fields:
- train_ai
- train_genai
- ai_use
summary_line: 3 quoted statements, read from trilo-chat's own page on 2026-11-10.
synthetic: false
tags:
- Artificial Intelligence
- Collaboration
- Productivity
- Workspace
- Chatbots
---
