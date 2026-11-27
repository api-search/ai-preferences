---
claim_count: 3
description: ''
doc:
  agent_actions:
    stance: conditional
    text: You may choose to connect an AI Agent to your account through an Authorized Connector or otherwise allow an AI agent to act on your behalf.
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: prohibited
    text: An AI Agent connected through an Authorized Connector may not make purchases or change your subscription on your behalf.
  ai_use:
    stance: unstated
    text: null
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: null
    x-probed: https://trustandwill.com
  train_ai:
    stance: prohibited
    text: We do not use any of your Estate Plan Content or Account Content to train external AI models.
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Trust & Will
provenance_date: '2026-11-10'
provider_name: Trust & Will
provider_slug: trust-will
slug: trust-will-ai-preferences
source_date: '2026-11-10'
source_filename: trust-will-ai-preferences.yml
source_heading: AI Preferences
source_page: https://trustandwill.com/security/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Trust & Will\naid: trust-will\nurl: https://trustandwill.com/security/terms\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\n  truncated: true\ntrain_ai:\n  stance: prohibited\n  text: We do not use any of your Estate Plan Content or Account Content to train external AI models.\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: conditional\n  text: You may choose to connect an AI Agent to your account through an Authorized Connector or otherwise allow\n    an AI agent to act on your behalf.\nagent_purchases:\n\
  \  stance: prohibited\n  text: An AI Agent connected through an Authorized Connector may not make purchases or change your subscription\n    on your behalf.\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://trustandwill.com\n"
source_yaml_url: https://artifacts.apis.io/trust-will/ai-preferences/trust-will-ai-preferences.yml
stated_fields:
- train_ai
- agent_actions
- agent_purchases
summary_line: 3 quoted statements, read from Trust & Will's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Estate Planning
- Wills And Trusts
- Probate
- Legal
- Financial Services
- Wealth Management
- Fintech
---
