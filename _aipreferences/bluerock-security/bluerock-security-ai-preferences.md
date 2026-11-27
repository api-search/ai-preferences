---
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: You may not use AI agents, robots, spiders, scrapers, or any other automated tools or processes to access, copy, or download the Service or any Content;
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
    ai_txt_url: https://www.bluerock.io/ai.txt
    aipref_header: false
    content_signals: true
    llms_txt_url: https://www.bluerock.io/llms.txt
    x-probed: https://www.bluerock.io
  train_ai:
    stance: conditional
    text: Unless we expressly agree in writing, You may not use the Service or any Content to build, train, or operate a competing registry, database, or security analysis product or service;
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Bluerock Security
provenance_date: '2026-11-09'
provider_name: Bluerock Security
provider_slug: bluerock-security
slug: bluerock-security-ai-preferences
source_date: '2026-11-09'
source_filename: bluerock-security-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.bluerock.io/legal/terms-of-use
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Bluerock Security\naid: bluerock-security\nurl: https://www.bluerock.io/legal/terms-of-use\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: conditional\n  text: Unless we expressly agree in writing, You may not use the Service or any Content to build, train, or operate\n    a competing registry, database, or security analysis product or service;\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: You may not use AI agents, robots, spiders, scrapers, or any other automated\
  \ tools or processes to access,\n    copy, or download the Service or any Content;\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: true\n  ai_txt_url: https://www.bluerock.io/ai.txt\n  llms_txt_url: https://www.bluerock.io/llms.txt\n  x-probed: https://www.bluerock.io\n"
source_yaml_url: https://artifacts.apis.io/bluerock-security/ai-preferences/bluerock-security-ai-preferences.yml
stated_fields:
- train_ai
- agent_actions
summary_line: 2 quoted statements, read from Bluerock Security's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Security
- AI Agents
- Agent Security
- MCP
- Observability
- Runtime Security
- AI Governance
- Guardrails
---
