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
    stance: conditional
    text: Customer will configure and limit the scope, permissions, and any transaction or spending authority of each Agentic Feature it enables
  ai_use:
    stance: unstated
    text: null
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: https://www.eve.legal/llms.txt
    x-probed: https://www.eve.legal
  train_ai:
    stance: prohibited
    text: use any part of the Service, Eve AI, the Documentation or Output to train, fine-tune, distill, evaluate, validate or otherwise develop or improve any data set, foundation model, machine learning model, or agent
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Eve
provenance_date: '2026-11-09'
provider_name: Eve
provider_slug: eve
slug: eve-ai-preferences
source_date: '2026-11-09'
source_filename: eve-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.eve.legal/eve-enterprise-terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Eve\naid: eve\nurl: https://www.eve.legal/eve-enterprise-terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\n  truncated: true\ntrain_ai:\n  stance: prohibited\n  text: use any part of the Service, Eve AI, the Documentation or Output to train, fine-tune, distill, evaluate,\n    validate or otherwise develop or improve any data set, foundation model, machine learning model, or agent\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: unstated\n  text: null\nagent_purchases:\n  stance: conditional\n  text: Customer\
  \ will configure and limit the scope, permissions, and any transaction or spending authority of each\n    Agentic Feature it enables\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://www.eve.legal/llms.txt\n  x-probed: https://www.eve.legal\n"
source_yaml_url: https://artifacts.apis.io/eve/ai-preferences/eve-ai-preferences.yml
stated_fields:
- train_ai
- agent_purchases
summary_line: 2 quoted statements, read from Eve's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Legal
- Legal AI
- Legal Tech
- Personal Injury
- Case Management
- Artificial Intelligence
- Document Review
- Software-as-a-Service
---
