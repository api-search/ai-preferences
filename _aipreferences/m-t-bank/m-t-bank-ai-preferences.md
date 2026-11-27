---
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: to launch or use any automated system, including without limitation “robots,” “spiders” or “offline readers,”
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
    x-probed: https://www.mtb.com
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
name: M&T Bank
provenance_date: '2026-11-10'
provider_name: M&T Bank
provider_slug: m-t-bank
slug: m-t-bank-ai-preferences
source_date: '2026-11-10'
source_filename: m-t-bank-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.mtb.com/help-center/bank-policies/terms-of-use
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: M&T Bank\naid: m-t-bank\nurl: https://www.mtb.com/help-center/bank-policies/terms-of-use\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: to launch or use any automated system, including without limitation “robots,” “spiders” or “offline readers,”\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n\
  \  x-probed: https://www.mtb.com\n"
source_yaml_url: https://artifacts.apis.io/m-t-bank/ai-preferences/m-t-bank-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from M&T Bank's own page on 2026-11-10.
synthetic: false
tags:
- Financial Services
- Banking
- United States
- Super-Regional Bank
- Treasury Management
- Payments
- Custody
- Fund Accounting
- Open Finance
---
