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
    stance: conditional
    text: Scratchpad may use third-party AI models and/or sub-processors to provide the AI Features
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: https://www.scratchpad.com/llms.txt
    x-probed: https://www.scratchpad.com
  train_ai:
    stance: prohibited
    text: use, or allow a third party to use, Customer Data, directly or indirectly, to train, validate, test, retrain, or improve any AI models, except as expressly set forth in this Agreement
  train_genai:
    stance: prohibited
    text: use, or allow a third party to use, Customer Data, directly or indirectly, to train, validate, test, retrain, or improve any AI models, except as expressly set forth in this Agreement
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Scratchpad
provenance_date: '2026-11-10'
provider_name: Scratchpad
provider_slug: scratchpad
slug: scratchpad-ai-preferences
source_date: '2026-11-10'
source_filename: scratchpad-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.scratchpad.com/legal/terms-of-service
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Scratchpad\naid: scratchpad\nurl: https://www.scratchpad.com/legal/terms-of-service\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: use, or allow a third party to use, Customer Data, directly or indirectly, to train, validate, test, retrain,\n    or improve any AI models, except as expressly set forth in this Agreement\ntrain_genai:\n  stance: prohibited\n  text: use, or allow a third party to use, Customer Data, directly or indirectly, to train, validate, test, retrain,\n    or improve any AI models, except as expressly set forth in this Agreement\nai_use:\n  stance: conditional\n  text:\
  \ Scratchpad may use third-party AI models and/or sub-processors to provide the AI Features\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: unstated\n  text: null\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://www.scratchpad.com/llms.txt\n  x-probed: https://www.scratchpad.com\n"
source_yaml_url: https://artifacts.apis.io/scratchpad/ai-preferences/scratchpad-ai-preferences.yml
stated_fields:
- train_ai
- train_genai
- ai_use
summary_line: 3 quoted statements, read from Scratchpad's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Productivity
- Sales
- CRM
- Salesforce
- Revenue Operations
- Artificial Intelligence
- Software-as-a-Service
- MCP
- Agents
- Sales Intelligence
---
