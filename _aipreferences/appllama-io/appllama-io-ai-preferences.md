---
claim_count: 4
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: All other automated access — crawlers, scripts, headless browsers, downloaders, browser extensions, and any use of our internal API outside the Appllama interface or the MCP — is not permitted without written permission.
  agent_onboarding:
    stance: conditional
    text: by authorising it with their Appllama account.
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: conditional
    text: an agent may study the library on your behalf; it may not extract it.
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: https://appllama.io/llms.txt
    x-probed: https://appllama.io
  train_ai:
    stance: prohibited
    text: use it to train, fine-tune, evaluate, benchmark or index a machine learning model
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Appllama
provenance_date: '2026-11-09'
provider_name: Appllama
provider_slug: appllama-io
slug: appllama-io-ai-preferences
source_date: '2026-11-09'
source_filename: appllama-io-ai-preferences.yml
source_heading: AI Preferences
source_page: https://appllama.io/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Appllama\naid: appllama-io\nurl: https://appllama.io/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: use it to train, fine-tune, evaluate, benchmark or index a machine learning model\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: conditional\n  text: an agent may study the library on your behalf; it may not extract it.\nagent_onboarding:\n  stance: conditional\n  text: by authorising it with their Appllama account.\nagent_actions:\n  stance: prohibited\n  text: All other automated access — crawlers, scripts, headless browsers, downloaders, browser extensions,\
  \ and\n    any use of our internal API outside the Appllama interface or the MCP — is not permitted without written permission.\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://appllama.io/llms.txt\n  x-probed: https://appllama.io\n"
source_yaml_url: https://artifacts.apis.io/appllama-io/ai-preferences/appllama-io-ai-preferences.yml
stated_fields:
- train_ai
- ai_use
- agent_onboarding
- agent_actions
summary_line: 4 quoted statements, read from Appllama's own page on 2026-11-09.
synthetic: false
tags:
- Design
- UI/UX
- Mobile
- Screens
- Marketplace
---
