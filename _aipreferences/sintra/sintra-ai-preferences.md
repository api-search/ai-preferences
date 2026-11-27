---
claim_count: 3
description: ''
doc:
  agent_actions:
    stance: conditional
    text: By enabling these features and connecting your third-party accounts, you expressly authorize the AI Assistant to act as your agent to perform the specific tasks you request or automate.
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: allowed
    text: The Services utilize advanced artificial intelligence technologies provided by third-party vendors, including but not limited to OpenAI (ChatGPT), Google (Gemini), Anthropic (Claude)
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: null
    x-probed: https://sintra.ai
  train_ai:
    stance: conditional
    text: The Company will not intentionally use your Confidential Information to train third-party foundation models unless expressly authorized.
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Sintra
provenance_date: '2026-11-10'
provider_name: Sintra
provider_slug: sintra
slug: sintra-ai-preferences
source_date: '2026-11-10'
source_filename: sintra-ai-preferences.yml
source_heading: AI Preferences
source_page: https://sintra.ai/legal/terms-and-conditions
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Sintra\naid: sintra\nurl: https://sintra.ai/legal/terms-and-conditions\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: conditional\n  text: The Company will not intentionally use your Confidential Information to train third-party foundation models\n    unless expressly authorized.\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: allowed\n  text: The Services utilize advanced artificial intelligence technologies provided by third-party vendors, including\n    but not limited to OpenAI (ChatGPT), Google (Gemini), Anthropic (Claude)\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n\
  \  stance: conditional\n  text: By enabling these features and connecting your third-party accounts, you expressly authorize the AI Assistant\n    to act as your agent to perform the specific tasks you request or automate.\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://sintra.ai\n"
source_yaml_url: https://artifacts.apis.io/sintra/ai-preferences/sintra-ai-preferences.yml
stated_fields:
- train_ai
- ai_use
- agent_actions
summary_line: 3 quoted statements, read from Sintra's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Artificial Intelligence
- AI Agents
- AI Employees
- Automation
- No-Code
- Productivity
- Customer Service
- Marketing
- Software-as-a-Service
- Small Business
---
