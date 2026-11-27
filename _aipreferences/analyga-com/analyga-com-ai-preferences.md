---
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: conditional
    text: You are responsible for all activity that occurs under your tenant, including activity performed by AI agents you configure with your credentials.
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: prohibited
    text: an agent may request a checkout URL, but only a human can complete payment.
  ai_use:
    stance: unstated
    text: null
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: https://analyga.com/llms.txt
    x-probed: https://analyga.com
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
name: analyga
provenance_date: '2026-11-09'
provider_name: analyga
provider_slug: analyga-com
slug: analyga-com-ai-preferences
source_date: '2026-11-09'
source_filename: analyga-com-ai-preferences.yml
source_heading: AI Preferences
source_page: https://analyga.com/terms.html
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: analyga\naid: analyga-com\nurl: https://analyga.com/terms.html\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: conditional\n  text: You are responsible for all activity that occurs under your tenant, including activity performed by AI agents\n    you configure with your credentials.\nagent_purchases:\n  stance: prohibited\n  text: an agent may request a checkout URL, but only a human can complete payment.\nsignals:\n\
  \  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://analyga.com/llms.txt\n  x-probed: https://analyga.com\n"
source_yaml_url: https://artifacts.apis.io/analyga-com/ai-preferences/analyga-com-ai-preferences.yml
stated_fields:
- agent_actions
- agent_purchases
summary_line: 2 quoted statements, read from analyga's own page on 2026-11-09.
synthetic: false
tags:
- AI-native
- Software-as-a-Service
- Revenue Analytics
- Dashboards
- MCP
---
