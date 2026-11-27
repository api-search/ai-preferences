---
claim_count: 3
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: generate automated searches, requests and queries, or to strip, scrape, or mine data from the Service
  agent_onboarding:
    stance: prohibited
    text: introducing software or automated agents or scripts to the Service so as to produce multiple accounts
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
    llms_txt_url: https://tlon.io/llms.txt
    x-probed: https://tlon.io
  train_ai:
    stance: conditional
    text: Your content is yours. We don’t want it, and we can’t use it without your consent.
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Tlon
provenance_date: '2026-11-10'
provider_name: Tlon
provider_slug: tlon-corporation
slug: tlon-corporation-ai-preferences
source_date: '2026-11-10'
source_filename: tlon-corporation-ai-preferences.yml
source_heading: AI Preferences
source_page: https://tlon.io/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Tlon\naid: tlon-corporation\nurl: https://tlon.io/terms\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: conditional\n  text: Your content is yours. We don’t want it, and we can’t use it without your consent.\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: prohibited\n  text: introducing software or automated agents or scripts to the Service so as to produce multiple accounts\nagent_actions:\n  stance: prohibited\n  text: generate automated searches, requests and queries, or to strip, scrape, or mine data from the Service\nagent_purchases:\n\
  \  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://tlon.io/llms.txt\n  x-probed: https://tlon.io\n"
source_yaml_url: https://artifacts.apis.io/tlon-corporation/ai-preferences/tlon-corporation-ai-preferences.yml
stated_fields:
- train_ai
- agent_onboarding
- agent_actions
summary_line: 3 quoted statements, read from Tlon's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Messaging
- Social
- Urbit
- Self-Hosting
- Decentralization
- Agents
- MCP
- Chat
- Hosting
---
