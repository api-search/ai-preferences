---
claim_count: 4
description: ''
doc:
  agent_actions:
    stance: conditional
    text: use any automated means, including bots, scripts or agents, to access or use the Platform in a manner that circumvents applicable account, access or usage limitations or otherwise interferes with the proper operation of the Platform
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: allowed
    text: Some features of the Platform may utilize artificial intelligence
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: https://www.coro.net/llms.txt
    x-probed: https://www.coro.net
  train_ai:
    stance: conditional
    text: Coro may use aggregated and de-identified Input and Output to improve the Platform and AI Features, provided such use does not identify you or any individual.
  train_genai:
    stance: prohibited
    text: Coro does not permit third-party providers to use data submitted to the AI Features
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Coro
provenance_date: '2026-11-09'
provider_name: Coro
provider_slug: coro
slug: coro-ai-preferences
source_date: '2026-11-09'
source_filename: coro-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.coro.net/legal/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Coro\naid: coro\nurl: https://www.coro.net/legal/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: conditional\n  text: Coro may use aggregated and de-identified Input and Output to improve the Platform and AI Features, provided\n    such use does not identify you or any individual.\ntrain_genai:\n  stance: prohibited\n  text: Coro does not permit third-party providers to use data submitted to the AI Features\nai_use:\n  stance: allowed\n  text: Some features of the Platform may utilize artificial intelligence\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: conditional\n\
  \  text: use any automated means, including bots, scripts or agents, to access or use the Platform in a manner that\n    circumvents applicable account, access or usage limitations or otherwise interferes with the proper operation\n    of the Platform\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://www.coro.net/llms.txt\n  x-probed: https://www.coro.net\n"
source_yaml_url: https://artifacts.apis.io/coro/ai-preferences/coro-ai-preferences.yml
stated_fields:
- train_ai
- train_genai
- ai_use
- agent_actions
summary_line: 4 quoted statements, read from Coro's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Cybersecurity
- Security
- Endpoint Security
- Email Security
- Cloud Security
- Data Protection
- MSP
- Webhook
- MCP
---
