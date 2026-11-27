---
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: Use any robot, spider, crawler, scraper, script, browser extension, offline reader or other automated interface not authorized by us to access the Site, scrape content, extract data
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
    x-probed: https://vendorpm.com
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
name: VendorPM
provenance_date: '2026-11-10'
provider_name: VendorPM
provider_slug: vendorpm
slug: vendorpm-ai-preferences
source_date: '2026-11-10'
source_filename: vendorpm-ai-preferences.yml
source_heading: AI Preferences
source_page: https://vendorpm.com/terms-of-services
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: VendorPM\naid: vendorpm\nurl: https://vendorpm.com/terms-of-services\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\n  truncated: true\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: Use any robot, spider, crawler, scraper, script, browser extension, offline reader or other automated interface\n    not authorized by us to access the Site, scrape content, extract data\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header:\
  \ false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://vendorpm.com\n"
source_yaml_url: https://artifacts.apis.io/vendorpm/ai-preferences/vendorpm-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from VendorPM's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Vertical Software
- PropTech
- Procurement
- Real Estate
- Property Management
- Vendor Management
- Contract Management
- Compliance
---
