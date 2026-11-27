---
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: conditional
    text: Use robots, spiders, web crawlers, scrapers, or similar automated tools to access or monitor the Dashboard or Services without our prior written consent;
  agent_onboarding:
    stance: prohibited
    text: Create or register Accounts, or aggregate financial institutions with the Services, through unauthorized automated means;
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
    x-probed: https://zoefinancial.com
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
name: Zoe Financial
provenance_date: '2026-11-10'
provider_name: Zoe Financial
provider_slug: zoe-financial
slug: zoe-financial-ai-preferences
source_date: '2026-11-10'
source_filename: zoe-financial-ai-preferences.yml
source_heading: AI Preferences
source_page: https://zoefinancial.com/terms-of-use
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Zoe Financial\naid: zoe-financial\nurl: https://zoefinancial.com/terms-of-use\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\n  truncated: true\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: prohibited\n  text: Create or register Accounts, or aggregate financial institutions with the Services, through unauthorized\n    automated means;\nagent_actions:\n  stance: conditional\n  text: Use robots, spiders, web crawlers, scrapers, or similar automated tools to access or monitor the Dashboard\n    or Services without\
  \ our prior written consent;\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://zoefinancial.com\n"
source_yaml_url: https://artifacts.apis.io/zoe-financial/ai-preferences/zoe-financial-ai-preferences.yml
stated_fields:
- agent_onboarding
- agent_actions
summary_line: 2 quoted statements, read from Zoe Financial's own page on 2026-11-10.
synthetic: false
tags:
- Wealth Management
- Financial Advisors
- TAMP
- Investment Management
- Registered Investment Adviser
- Brokerage
- Financial Services
- Portfolio Management
- Fintech
---
