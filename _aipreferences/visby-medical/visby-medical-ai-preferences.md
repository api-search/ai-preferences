---
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: to spam, phish, pharm, pretext, spider, crawl, or scrape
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
    llms_txt_url: https://visby.com/llms.txt
    x-probed: https://visby.com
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
name: Visby Medical
provenance_date: '2026-11-10'
provider_name: Visby Medical
provider_slug: visby-medical
slug: visby-medical-ai-preferences
source_date: '2026-11-10'
source_filename: visby-medical-ai-preferences.yml
source_heading: AI Preferences
source_page: https://visby.com/policies/terms-of-service
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Visby Medical\naid: visby-medical\nurl: https://visby.com/policies/terms-of-service\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: to spam, phish, pharm, pretext, spider, crawl, or scrape\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://visby.com/llms.txt\n  x-probed: https://visby.com\n"
source_yaml_url: https://artifacts.apis.io/visby-medical/ai-preferences/visby-medical-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from Visby Medical's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Digital Biology
- Diagnostics
- Molecular Diagnostics
- PCR
- Point of Care
- Healthcare
- Sexual Health
- Medical Devices
- Telehealth
- At-Home Testing
- FDA-Approved
---
