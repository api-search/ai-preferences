---
claim_count: 4
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: You may not use any “deep-link”, “page-scrape”, “robot”, “spider” or other automatic device, program, algorithm or methodology
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: conditional
    text: may only use Your AI Outputs to provide the Service
  signals:
    ai_txt_url: null
    aipref_header: null
    content_signals: null
    llms_txt_url: null
    x-probed: https://glue.ai
  train_ai:
    stance: prohibited
    text: we do not permit third-party large language models (LLMs) to use Your Content or Your AI Outputs to develop or improve their services.
  train_genai:
    stance: prohibited
    text: we do not permit third-party large language models (LLMs) to use Your Content or Your AI Outputs to develop or improve their services.
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Glue
provenance_date: '2026-11-09'
provider_name: Glue
provider_slug: glue
slug: glue-ai-preferences
source_date: '2026-11-09'
source_filename: glue-ai-preferences.yml
source_heading: AI Preferences
source_page: https://glue.ai/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Glue\naid: glue\nurl: https://glue.ai/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: we do not permit third-party large language models (LLMs) to use Your Content or Your AI Outputs to develop\n    or improve their services.\ntrain_genai:\n  stance: prohibited\n  text: we do not permit third-party large language models (LLMs) to use Your Content or Your AI Outputs to develop\n    or improve their services.\nai_use:\n  stance: conditional\n  text: may only use Your AI Outputs to provide the Service\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n\
  \  text: You may not use any “deep-link”, “page-scrape”, “robot”, “spider” or other automatic device, program, algorithm\n    or methodology\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: null\n  content_signals: null\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://glue.ai\n"
source_yaml_url: https://artifacts.apis.io/glue/ai-preferences/glue-ai-preferences.yml
stated_fields:
- train_ai
- train_genai
- ai_use
- agent_actions
summary_line: 4 quoted statements, read from Glue's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Software-as-a-Service
- Team Communication
- Messaging
- Collaboration
- GraphQL
- Webhook
- MCP
- Productivity
- AI Agents
---
