---
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: scrape, crawl, or use automated means to access or extract data from the Service without Vault12's prior written consent
  agent_onboarding:
    stance: prohibited
    text: use bots, scripts, or other automated means to create multiple accounts, registrations, or Guardian Rewards Program entries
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
    llms_txt_url: null
    x-probed: https://vault12.com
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
name: Vault12
provenance_date: '2026-11-10'
provider_name: Vault12
provider_slug: vault12
slug: vault12-ai-preferences
source_date: '2026-11-10'
source_filename: vault12-ai-preferences.yml
source_heading: AI Preferences
source_page: https://vault12.com/terms/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Vault12\naid: vault12\nurl: https://vault12.com/terms/\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: prohibited\n  text: use bots, scripts, or other automated means to create multiple accounts, registrations, or Guardian Rewards\n    Program entries\nagent_actions:\n  stance: prohibited\n  text: scrape, crawl, or use automated means to access or extract data from the Service without Vault12's prior\n    written consent\nagent_purchases:\n  stance: unstated\n  text:\
  \ null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://vault12.com\n"
source_yaml_url: https://artifacts.apis.io/vault12/ai-preferences/vault12-ai-preferences.yml
stated_fields:
- agent_onboarding
- agent_actions
summary_line: 2 quoted statements, read from Vault12's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Cryptocurrency
- Security
- Backup
- Inheritance
- Wallets
- Cryptography
- Secret Sharing
- Key Management
---
