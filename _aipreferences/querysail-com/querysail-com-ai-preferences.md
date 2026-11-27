---
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: conditional
    text: We may rate limit or suspend accounts that put the service or Google's quotas at risk.
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: allowed
    text: for use in ChatGPT, Codex and other AI assistants that support MCP.
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: true
    llms_txt_url: https://querysail.com/llms.txt
    x-probed: https://querysail.com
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
name: querysail-com
provenance_date: '2026-11-10'
provider_name: querysail-com
provider_slug: querysail-com
slug: querysail-com-ai-preferences
source_date: '2026-11-10'
source_filename: querysail-com-ai-preferences.yml
source_heading: AI Preferences
source_page: https://querysail.com/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: querysail-com\naid: querysail-com\nurl: https://querysail.com/terms\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: allowed\n  text: for use in ChatGPT, Codex and other AI assistants that support MCP.\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: conditional\n  text: We may rate limit or suspend accounts that put the service or Google's quotas at risk.\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: true\n  ai_txt_url: null\n\
  \  llms_txt_url: https://querysail.com/llms.txt\n  x-probed: https://querysail.com\n"
source_yaml_url: https://artifacts.apis.io/querysail-com/ai-preferences/querysail-com-ai-preferences.yml
stated_fields:
- ai_use
- agent_actions
summary_line: 2 quoted statements, read from querysail-com's own page on 2026-11-10.
synthetic: false
tags:
- MCP
- Google Search Console
- Google Analytics
- AI Assistant
- Software-as-a-Service
---
