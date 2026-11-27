---
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: conditional
    text: We do not review or endorse MCP clients, and we do not send ledger data until you approve a client.
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: conditional
    text: You may connect a third-party AI app to BeanHub using MCP. That app is a Third-Party Service. You choose the app, the books it may access, and whether it may update those books.
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: null
    x-probed: https://beanhub.io
  train_ai:
    stance: unstated
    text: null
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: BeanHub
provenance_date: '2026-11-09'
provider_name: BeanHub
provider_slug: beanhub-io
slug: beanhub-io-ai-preferences
source_date: '2026-11-09'
source_filename: beanhub-io-ai-preferences.yml
source_heading: AI Preferences
source_page: https://beanhub.io/terms-of-service/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: BeanHub\naid: beanhub-io\nurl: https://beanhub.io/terms-of-service/\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: conditional\n  text: You may connect a third-party AI app to BeanHub using MCP. That app is a Third-Party Service. You choose\n    the app, the books it may access, and whether it may update those books.\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: conditional\n  text: We do not review or endorse MCP clients, and we do not send ledger data until you approve a client.\n\
  agent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://beanhub.io\n"
source_yaml_url: https://artifacts.apis.io/beanhub-io/ai-preferences/beanhub-io-ai-preferences.yml
stated_fields:
- ai_use
- agent_actions
summary_line: 2 quoted statements, read from BeanHub's own page on 2026-11-09.
synthetic: false
tags:
- Accounting
- Software-as-a-Service
- Open Source
- Finance
- Bookkeeping
- Developer Tools
- Company
---
