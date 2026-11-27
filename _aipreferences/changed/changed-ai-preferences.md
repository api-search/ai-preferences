---
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: (e) use automated systems or bots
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
    x-probed: https://gochanged.com
  train_ai:
    stance: prohibited
    text: We do not use Equifax credit data for model development, calibration, or resale.
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: ChangEd
provenance_date: '2026-11-09'
provider_name: ChangEd
provider_slug: changed
slug: changed-ai-preferences
source_date: '2026-11-09'
source_filename: changed-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.gochanged.com/terms-of-use
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: ChangEd\naid: changed\nurl: https://www.gochanged.com/terms-of-use\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\n  truncated: true\ntrain_ai:\n  stance: prohibited\n  text: We do not use Equifax credit data for model development, calibration, or resale.\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: (e) use automated systems or bots\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n\
  \  x-probed: https://gochanged.com\n"
source_yaml_url: https://artifacts.apis.io/changed/ai-preferences/changed-ai-preferences.yml
stated_fields:
- train_ai
- agent_actions
summary_line: 2 quoted statements, read from ChangEd's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Fintech
- Financial Services
- Debt Payoff
- Student Loans
- Personal Finance
- Savings
- Consumer App
---
