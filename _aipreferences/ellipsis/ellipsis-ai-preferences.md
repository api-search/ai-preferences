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
    stance: allowed
    text: Provider may process these materials for inference to provide the Product according to Customer's instructions.
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: https://www.ellipsis.dev/llms.txt
    x-probed: https://www.ellipsis.dev
  train_ai:
    stance: prohibited
    text: Provider will not use, or permit its subprocessors to use, Customer Content, outputs generated for Customer, or data derived from either, including aggregated or de-identified versions, to train, fine-tune, or improve artificial intelligence or machine learning models.
  train_genai:
    stance: prohibited
    text: Provider will not use, or permit its subprocessors to use, Customer Content, outputs generated for Customer, or data derived from either, including aggregated or de-identified versions, to train, fine-tune, or improve artificial intelligence or machine learning models.
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Ellipsis
provenance_date: '2026-11-09'
provider_name: Ellipsis
provider_slug: ellipsis
slug: ellipsis-ai-preferences
source_date: '2026-11-09'
source_filename: ellipsis-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.ellipsis.dev/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Ellipsis\naid: ellipsis\nurl: https://www.ellipsis.dev/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: Provider will not use, or permit its subprocessors to use, Customer Content, outputs generated for Customer,\n    or data derived from either, including aggregated or de-identified versions, to train, fine-tune, or improve\n    artificial intelligence or machine learning models.\ntrain_genai:\n  stance: prohibited\n  text: Provider will not use, or permit its subprocessors to use, Customer Content, outputs generated for Customer,\n    or data derived from either, including aggregated\
  \ or de-identified versions, to train, fine-tune, or improve\n    artificial intelligence or machine learning models.\nai_use:\n  stance: allowed\n  text: Provider may process these materials for inference to provide the Product according to Customer's instructions.\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: unstated\n  text: null\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://www.ellipsis.dev/llms.txt\n  x-probed: https://www.ellipsis.dev\n"
source_yaml_url: https://artifacts.apis.io/ellipsis/ai-preferences/ellipsis-ai-preferences.yml
stated_fields:
- train_ai
- train_genai
- ai_use
summary_line: 3 quoted statements, read from Ellipsis's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Code Review
- AI Agents
- Coding Agents
- Developer Tools
- Software Development
- Automation
- DevOps
- Pull Requests
---
