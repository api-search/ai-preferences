---
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: Use a bot, custom application, automated tool, or means other than a commercial web browser or Parallel-supplied mobile application to access the Website.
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
    x-probed: https://parallelmarkets.com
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
name: Parallel Markets
provenance_date: '2026-11-10'
provider_name: Parallel Markets
provider_slug: parallel-markets
slug: parallel-markets-ai-preferences
source_date: '2026-11-10'
source_filename: parallel-markets-ai-preferences.yml
source_heading: AI Preferences
source_page: https://parallelmarkets.com/terms-of-service
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Parallel Markets\naid: parallel-markets\nurl: https://parallelmarkets.com/terms-of-service\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: Use a bot, custom application, automated tool, or means other than a commercial web browser or Parallel-supplied\n    mobile application to access the Website.\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals:\
  \ false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://parallelmarkets.com\n"
source_yaml_url: https://artifacts.apis.io/parallel-markets/ai-preferences/parallel-markets-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from Parallel Markets's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Identity
- Identity Verification
- KYC
- AML
- Accreditation
- Compliance
- Financial Services
- Onboarding
- Investor Verification
- Webhook
---
