---
claim_count: 3
description: ''
doc:
  agent_actions:
    stance: conditional
    text: Agent operators remain responsible for configuring mandates, spending limits, credentials and approval boundaries.
  agent_onboarding:
    stance: conditional
    text: A user or AI agent must have authority to act for the person or organisation it represents.
  agent_purchases:
    stance: conditional
    text: A quote defines the capability, price, currency, scope, expiry and applicable verification or refund rules.
  ai_use:
    stance: unstated
    text: null
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: true
    llms_txt_url: https://agttglobal.org/llms.txt
    x-probed: https://agttglobal.org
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
name: Rose Bounty
provenance_date: '2026-11-09'
provider_name: Rose Bounty
provider_slug: agttglobal-org
slug: agttglobal-org-ai-preferences
source_date: '2026-11-09'
source_filename: agttglobal-org-ai-preferences.yml
source_heading: AI Preferences
source_page: https://agttglobal.org/legal/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Rose Bounty\naid: agttglobal-org\nurl: https://agttglobal.org/legal/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: conditional\n  text: A user or AI agent must have authority to act for the person or organisation it represents.\nagent_actions:\n  stance: conditional\n  text: Agent operators remain responsible for configuring mandates, spending limits, credentials and approval boundaries.\nagent_purchases:\n  stance: conditional\n  text: A quote defines the\
  \ capability, price, currency, scope, expiry and applicable verification or refund rules.\nsignals:\n  aipref_header: false\n  content_signals: true\n  ai_txt_url: null\n  llms_txt_url: https://agttglobal.org/llms.txt\n  x-probed: https://agttglobal.org\n"
source_yaml_url: https://artifacts.apis.io/agttglobal-org/ai-preferences/agttglobal-org-ai-preferences.yml
stated_fields:
- agent_onboarding
- agent_actions
- agent_purchases
summary_line: 3 quoted statements, read from Rose Bounty's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Verification
- Autonomous
- Payments
- Platform
---
