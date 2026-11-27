---
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: 'Without our prior consent, you may not: use any automated means to access this Platform or collect any information from the Platform (including, without limitation, by using robots, spiders, scripts, or other automatic devices or programs)'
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
    llms_txt_url: null
    x-probed: https://www.masterworks.com
  train_ai:
    stance: conditional
    text: Inputs or outputs from AI Features may be used by Masterworks for AI training or improvement purposes as described in the Privacy Policy or with User consent.
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Masterworks
provenance_date: '2026-11-10'
provider_name: Masterworks
provider_slug: masterworks
slug: masterworks-ai-preferences
source_date: '2026-11-10'
source_filename: masterworks-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.masterworks.com/about/terms-of-use
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Masterworks\naid: masterworks\nurl: https://www.masterworks.com/about/terms-of-use\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\n  truncated: true\ntrain_ai:\n  stance: conditional\n  text: Inputs or outputs from AI Features may be used by Masterworks for AI training or improvement purposes as\n    described in the Privacy Policy or with User consent.\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: 'Without our prior consent, you may not: use any automated means to access this Platform\
  \ or collect any\n    information from the Platform (including, without limitation, by using robots, spiders, scripts, or other automatic\n    devices or programs)'\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://www.masterworks.com\n"
source_yaml_url: https://artifacts.apis.io/masterworks/ai-preferences/masterworks-ai-preferences.yml
stated_fields:
- train_ai
- agent_actions
summary_line: 2 quoted statements, read from Masterworks's own page on 2026-11-10.
synthetic: false
tags:
- Art
- Art Investing
- Alternative Investments
- Fintech
- Investing
- Securities
- Fractional Ownership
- Secondary Market
- Wealth Management
- Regulation A
- GraphQL
---
