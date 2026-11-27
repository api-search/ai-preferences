---
claim_count: 3
description: ''
doc:
  agent_actions:
    stance: allowed
    text: Your agent may read and send messages, create and modify files, browse the web, call external APIs, make purchases or commitments where you have enabled that capability
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: conditional
    text: make purchases or commitments where you have enabled that capability
  ai_use:
    stance: unstated
    text: null
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: https://operator.io/llms.txt
    x-probed: https://operator.io
  train_ai:
    stance: prohibited
    text: we do not use the contents of your instance configurations or your agent conversations to train AI models
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Operator.io
provenance_date: '2026-11-10'
provider_name: Operator.io
provider_slug: operator
slug: operator-ai-preferences
source_date: '2026-11-10'
source_filename: operator-ai-preferences.yml
source_heading: AI Preferences
source_page: https://operator.io/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Operator.io\naid: operator\nurl: https://operator.io/terms\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: we do not use the contents of your instance configurations or your agent conversations to train AI models\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: allowed\n  text: Your agent may read and send messages, create and modify files, browse the web, call external APIs, make\n    purchases or commitments where you have enabled that capability\nagent_purchases:\n\
  \  stance: conditional\n  text: make purchases or commitments where you have enabled that capability\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://operator.io/llms.txt\n  x-probed: https://operator.io\n"
source_yaml_url: https://artifacts.apis.io/operator/ai-preferences/operator-ai-preferences.yml
stated_fields:
- train_ai
- agent_actions
- agent_purchases
summary_line: 3 quoted statements, read from Operator.io's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Artificial Intelligence
- Productivity
- Automation
- Software-as-a-Service
---
