---
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: You will not use any data mining software, robots, spiders or similar data gathering and extraction tools to retrieve, index, “scrape,” “data mine,” or in any way gather content or data from the Services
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
    llms_txt_url: https://www.truevault.com/llms.txt
    x-probed: https://www.truevault.com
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
name: TrueVault
provenance_date: '2026-11-10'
provider_name: TrueVault
provider_slug: truevault
slug: truevault-ai-preferences
source_date: '2026-11-10'
source_filename: truevault-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.truevault.com/legal/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: TrueVault\naid: truevault\nurl: https://www.truevault.com/legal/terms\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: You will not use any data mining software, robots, spiders or similar data gathering and extraction tools\n    to retrieve, index, “scrape,” “data mine,” or in any way gather content or data from the Services\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header:\
  \ false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://www.truevault.com/llms.txt\n  x-probed: https://www.truevault.com\n"
source_yaml_url: https://artifacts.apis.io/truevault/ai-preferences/truevault-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from TrueVault's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Privacy
- Security
- Compliance
- HIPAA
- Data Storage
- Encryption
- Identity
- PII
---
