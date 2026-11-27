---
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: Use any robots, spiders, or similar data mining, data gathering or extraction tools or manual processes to collect, gather or copy any content or information from any service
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
    llms_txt_url: https://www.advisorcheck.com/llms.txt
    x-probed: https://www.advisorcheck.com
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
name: AdvisorCheck
provenance_date: '2026-11-09'
provider_name: AdvisorCheck
provider_slug: advisorcheck
slug: advisorcheck-ai-preferences
source_date: '2026-11-09'
source_filename: advisorcheck-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.advisorcheck.com/terms-of-use
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: AdvisorCheck\naid: advisorcheck\nurl: https://www.advisorcheck.com/terms-of-use\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\n  truncated: true\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: Use any robots, spiders, or similar data mining, data gathering or extraction tools or manual processes\n    to collect, gather or copy any content or information from any service\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header:\
  \ false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://www.advisorcheck.com/llms.txt\n  x-probed: https://www.advisorcheck.com\n"
source_yaml_url: https://artifacts.apis.io/advisorcheck/ai-preferences/advisorcheck-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from AdvisorCheck's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Financial Services
- Fintech
- Regulatory Data
- Background Checks
- Investor Protection
- Financial Advisors
- Wealth Management
- Consumer Finance
- Compliance
---
