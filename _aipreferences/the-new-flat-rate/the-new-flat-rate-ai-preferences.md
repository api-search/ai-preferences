---
claim_count: 2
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
    stance: conditional
    text: Upload proprietary TNFR content into publicly accessible AI platforms for redistribution or commercial use.
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: null
    x-probed: https://thenewflatrate.com
  train_ai:
    stance: prohibited
    text: Train artificial intelligence or machine learning models;
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: The New Flat Rate
provenance_date: '2026-11-10'
provider_name: The New Flat Rate
provider_slug: the-new-flat-rate
slug: the-new-flat-rate-ai-preferences
source_date: '2026-11-10'
source_filename: the-new-flat-rate-ai-preferences.yml
source_heading: AI Preferences
source_page: https://thenewflatrate.com/member-user-agreement
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: The New Flat Rate\naid: the-new-flat-rate\nurl: https://thenewflatrate.com/member-user-agreement\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: Train artificial intelligence or machine learning models;\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: conditional\n  text: Upload proprietary TNFR content into publicly accessible AI platforms for redistribution or commercial use.\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: unstated\n  text: null\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n \
  \ content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://thenewflatrate.com\n"
source_yaml_url: https://artifacts.apis.io/the-new-flat-rate/ai-preferences/the-new-flat-rate-ai-preferences.yml
stated_fields:
- train_ai
- ai_use
summary_line: 2 quoted statements, read from The New Flat Rate's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Pricing
- Software
- Contractors
- HVAC
---
