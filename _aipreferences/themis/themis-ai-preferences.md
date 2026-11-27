---
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: access or search the Service and Site by any means other than Themis’s publicly supported interfaces (for example, “scraping”)
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: prohibited
    text: you may not alter, delete, obscure, or conceal any trademark, copyright or other notice appearing in any Themis Materials
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: null
    x-probed: https://themis.com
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
name: Themis
provenance_date: '2026-11-10'
provider_name: Themis
provider_slug: themis
slug: themis-ai-preferences
source_date: '2026-11-10'
source_filename: themis-ai-preferences.yml
source_heading: AI Preferences
source_page: https://themis.com/terms-of-service
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Themis\naid: themis\nurl: https://themis.com/terms-of-service\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: prohibited\n  text: you may not alter, delete, obscure, or conceal any trademark, copyright or other notice appearing in any\n    Themis Materials\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: access or search the Service and Site by any means other than Themis’s publicly supported interfaces (for\n    example, “scraping”)\nagent_purchases:\n  stance: unstated\n\
  \  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://themis.com\n"
source_yaml_url: https://artifacts.apis.io/themis/ai-preferences/themis-ai-preferences.yml
stated_fields:
- ai_use
- agent_actions
summary_line: 2 quoted statements, read from Themis's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Compliance
- Governance Risk Compliance
- Risk Management
- Vendor Management
- Audit
- Fintech
- Banking
- RegTech
---
