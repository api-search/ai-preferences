---
api_specs:
- filename: aside-download-api-openapi.yml
  format: yaml
  label: Aside Download API
  slug: aside-download-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aside/openapi/aside-download-api-openapi.yml
claim_count: 5
description: ''
doc:
  agent_actions:
    stance: allowed
    text: When you ask Aside to act, you authorize us to access, process, and use the information and accounts you provide or make available for that task.
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: conditional
    text: Be especially careful with messages, purchases, payments, bookings, account changes, data deletion, publication, sensitive information
  ai_use:
    stance: allowed
    text: Aside can use browser context, browsing history, cookies, passwords, passkeys, notifications, webpages, files, and related data to help you complete tasks.
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: https://aside.com/llms.txt
    x-probed: https://aside.com
  train_ai:
    stance: conditional
    text: By default, we do not use your User Content, Output, browser context, browsing history, password manager data, or files to train AI models.
  train_genai:
    stance: conditional
    text: By default, we do not use your User Content, Output, browser context, browsing history, password manager data, or files to train AI models.
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Aside
provenance_date: '2026-11-09'
provider_name: Aside
provider_slug: aside
slug: aside-ai-preferences
source_date: '2026-11-09'
source_filename: aside-ai-preferences.yml
source_heading: AI Preferences
source_page: https://aside.com/policy/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Aside\naid: aside\nurl: https://aside.com/policy/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: conditional\n  text: By default, we do not use your User Content, Output, browser context, browsing history, password manager\n    data, or files to train AI models.\ntrain_genai:\n  stance: conditional\n  text: By default, we do not use your User Content, Output, browser context, browsing history, password manager\n    data, or files to train AI models.\nai_use:\n  stance: allowed\n  text: Aside can use browser context, browsing history, cookies, passwords, passkeys, notifications, webpages,\n    files,\
  \ and related data to help you complete tasks.\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: allowed\n  text: When you ask Aside to act, you authorize us to access, process, and use the information and accounts you\n    provide or make available for that task.\nagent_purchases:\n  stance: conditional\n  text: Be especially careful with messages, purchases, payments, bookings, account changes, data deletion, publication,\n    sensitive information\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://aside.com/llms.txt\n  x-probed: https://aside.com\n"
source_yaml_url: https://artifacts.apis.io/aside/ai-preferences/aside-ai-preferences.yml
stated_fields:
- train_ai
- train_genai
- ai_use
- agent_actions
- agent_purchases
summary_line: 5 quoted statements, read from Aside's own page on 2026-11-09.
synthetic: false
tags:
- Company
- AI Browser
- Browser Agent
- Automation
- MCP
- CLI
- Password Manager
- AI Agents
- Browser Automation
- Developer Tools
- Y Combinator
---
