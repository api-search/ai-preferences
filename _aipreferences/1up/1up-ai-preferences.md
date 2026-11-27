---
claim_count: 1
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
    stance: unstated
    text: null
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: https://1up.ai/llms.txt
    x-probed: https://1up.ai
  train_ai:
    stance: conditional
    text: Service Provider will not use Customer Information, and will not permit any Third-Party Services used to deliver the Service Provider Solution to use Customer Information, to train or improve generalized machine learning or artificial intelligence models that are made available to other customers or the public.
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: 1up
provenance_date: '2026-11-09'
provider_name: 1up
provider_slug: 1up
slug: 1up-ai-preferences
source_date: '2026-11-09'
source_filename: 1up-ai-preferences.yml
source_heading: AI Preferences
source_page: https://1up.ai/legal/terms-of-service
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: 1up\naid: 1up\nurl: https://1up.ai/legal/terms-of-service\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: conditional\n  text: Service Provider will not use Customer Information, and will not permit any Third-Party Services used to\n    deliver the Service Provider Solution to use Customer Information, to train or improve generalized machine learning\n    or artificial intelligence models that are made available to other customers or the public.\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n\
  \  stance: unstated\n  text: null\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://1up.ai/llms.txt\n  x-probed: https://1up.ai\n"
source_yaml_url: https://artifacts.apis.io/1up/ai-preferences/1up-ai-preferences.yml
stated_fields:
- train_ai
summary_line: 1 quoted statement, read from 1up's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Artificial Intelligence
- Sales Enablement
- Knowledge Management
- RFP Automation
- Security Questionnaires
- MCP
- Agents
- Software-as-a-Service
- Revenue Operations
---
