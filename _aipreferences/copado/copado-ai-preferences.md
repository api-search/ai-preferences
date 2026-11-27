---
claim_count: 3
description: ''
doc:
  agent_actions:
    stance: conditional
    text: use or launch any robotic or automated system, that scrapes or accesses a Site in a manner that sends more request messages to the servers hosting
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
    llms_txt_url: null
    x-probed: https://www.copado.com
  train_ai:
    stance: prohibited
    text: any use of the Site or the Content for training any LLMs, artificial-intelligence, knowledge-base, or similar libraries of content
  train_genai:
    stance: prohibited
    text: any use of the Site or the Content for training any LLMs, artificial-intelligence, knowledge-base, or similar libraries of content
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Copado
provenance_date: '2026-11-09'
provider_name: Copado
provider_slug: copado
slug: copado-ai-preferences
source_date: '2026-11-09'
source_filename: copado-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.copado.com/legal/terms-of-use
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Copado\naid: copado\nurl: https://www.copado.com/legal/terms-of-use\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: any use of the Site or the Content for training any LLMs, artificial-intelligence, knowledge-base, or similar\n    libraries of content\ntrain_genai:\n  stance: prohibited\n  text: any use of the Site or the Content for training any LLMs, artificial-intelligence, knowledge-base, or similar\n    libraries of content\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: conditional\n  text: use or launch any\
  \ robotic or automated system, that scrapes or accesses a Site in a manner that sends more\n    request messages to the servers hosting\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://www.copado.com\n"
source_yaml_url: https://artifacts.apis.io/copado/ai-preferences/copado-ai-preferences.yml
stated_fields:
- train_ai
- train_genai
- agent_actions
summary_line: 3 quoted statements, read from Copado's own page on 2026-11-09.
synthetic: false
tags:
- Company
- DevOps
- Salesforce
- CI/CD
- Release Management
- Testing
- DevSecOps
- Low-Code
---
