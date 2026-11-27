---
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: conditional
    text: Use any engine, software, tool, agent, device, mechanism or the like to access, search, download, or use the Platform or Services in any way other than through our publicly supported interfaces;
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: conditional
    text: you are responsible for providing appropriate notice to your users, including end users accessing AI through your platform, that is sufficient for them to understand the limitations of any AI features being used
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: https://yellow.ai/llms.txt
    x-probed: https://yellow.ai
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
name: Yellow.ai
provenance_date: '2026-11-10'
provider_name: Yellow.ai
provider_slug: yellowai
slug: yellowai-ai-preferences
source_date: '2026-11-10'
source_filename: yellowai-ai-preferences.yml
source_heading: AI Preferences
source_page: https://yellow.ai/terms-of-service/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Yellow.ai\naid: yellowai\nurl: https://yellow.ai/terms-of-service/\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: conditional\n  text: you are responsible for providing appropriate notice to your users, including end users accessing AI through\n    your platform, that is sufficient for them to understand the limitations of any AI features being used\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: conditional\n  text: Use any engine, software, tool, agent, device, mechanism or the like\
  \ to access, search, download, or use\n    the Platform or Services in any way other than through our publicly supported interfaces;\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://yellow.ai/llms.txt\n  x-probed: https://yellow.ai\n"
source_yaml_url: https://artifacts.apis.io/yellowai/ai-preferences/yellowai-ai-preferences.yml
stated_fields:
- ai_use
- agent_actions
summary_line: 2 quoted statements, read from Yellow.ai's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Artificial Intelligence
- Conversational AI
- Chatbots
- Voice AI
- Customer Service
- AI Agents
---
