---
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: conditional
    text: If you allow software, an AI agent, or another person to use the Services through your account or credentials, you are responsible for its actions as if they were your own.
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: unstated
    text: null
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: true
    llms_txt_url: https://www.zinc.com/llms.txt
    x-probed: https://zinc.com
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
name: Zinc
provenance_date: '2026-11-10'
provider_name: Zinc
provider_slug: zinc-com
slug: zinc-com-ai-preferences
source_date: '2026-11-10'
source_filename: zinc-com-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.zinc.com/legal/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Zinc\naid: zinc-com\nurl: https://www.zinc.com/legal/terms\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: conditional\n  text: If you allow software, an AI agent, or another person to use the Services through your account or credentials,\n    you are responsible for its actions as if they were your own.\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: true\n\
  \  ai_txt_url: null\n  llms_txt_url: https://www.zinc.com/llms.txt\n  x-probed: https://zinc.com\n"
source_yaml_url: https://artifacts.apis.io/zinc-com/ai-preferences/zinc-com-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from Zinc's own page on 2026-11-10.
synthetic: false
tags:
- E‑commerce API
- Product Search
- Order Automation
- Retail Integration
- Procurement
---
