---
claim_count: 3
description: ''
doc:
  agent_actions:
    stance: conditional
    text: Except for user-initiated actions through Context's official browser extensions, you may create pastes by automated means only through interfaces we expressly designate for automated creation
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
    llms_txt_url: https://ctxt.io/llms.txt
    x-probed: https://ctxt.io
  train_ai:
    stance: prohibited
    text: We don't train on your data.
  train_genai:
    stance: prohibited
    text: Context will not use Content to train or fine-tune generative AI models, will not provide Content to a third party for that purpose, and does not permit its service providers to use Content for that purpose.
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Context
provenance_date: '2026-11-09'
provider_name: Context
provider_slug: ctxt-io
slug: ctxt-io-ai-preferences
source_date: '2026-11-09'
source_filename: ctxt-io-ai-preferences.yml
source_heading: AI Preferences
source_page: https://ctxt.io/tos
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Context\naid: ctxt-io\nurl: https://ctxt.io/tos\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: We don't train on your data.\ntrain_genai:\n  stance: prohibited\n  text: Context will not use Content to train or fine-tune generative AI models, will not provide Content to a third\n    party for that purpose, and does not permit its service providers to use Content for that purpose.\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: conditional\n  text: Except for user-initiated actions through Context's official browser\
  \ extensions, you may create pastes by\n    automated means only through interfaces we expressly designate for automated creation\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://ctxt.io/llms.txt\n  x-probed: https://ctxt.io\n"
source_yaml_url: https://artifacts.apis.io/ctxt-io/ai-preferences/ctxt-io-ai-preferences.yml
stated_fields:
- train_ai
- train_genai
- agent_actions
summary_line: 3 quoted statements, read from Context's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Pastebin
- Content Sharing
- MCP
- AI Agents
- Browser Extension
- Developer Tools
---
