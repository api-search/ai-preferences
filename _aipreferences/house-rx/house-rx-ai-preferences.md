---
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: scrape or crawl the House Rx Application using a Web Robot, Web Crawler, Spider or related technology.
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: unstated
    text: House Rx may utilize HIPAA-compliant artificial intelligence ("AI") solutions in the performance of its services and related workflows.
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: null
    x-probed: https://www.houserx.com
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
name: House Rx
provenance_date: '2026-11-09'
provider_name: House Rx
provider_slug: house-rx
slug: house-rx-ai-preferences
source_date: '2026-11-09'
source_filename: house-rx-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.houserx.com/customer-terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: House Rx\naid: house-rx\nurl: https://www.houserx.com/customer-terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\n  truncated: true\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: House Rx may utilize HIPAA-compliant artificial intelligence (\"AI\") solutions in the performance of its\n    services and related workflows.\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: scrape or crawl the House Rx Application using a Web Robot, Web Crawler, Spider or related technology.\nagent_purchases:\n \
  \ stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://www.houserx.com\n"
source_yaml_url: https://artifacts.apis.io/house-rx/ai-preferences/house-rx-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from House Rx's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Healthcare
- Specialty Pharmacy
- Pharmacy
- Medically Integrated Dispensing
- Prior Authorization
- Health Tech
- EHR Integration
- Patient Care
---
