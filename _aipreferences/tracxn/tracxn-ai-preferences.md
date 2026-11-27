---
api_specs:
- filename: overview
  format: yaml
  label: Tracxn API
  slug: tracxn-api
  spec_type: Postman
  url: https://www.postman.com/tracxnapi/tracxn-api/overview
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: The use of web crawlers, robots, spiders, or any automated methods to continuously or automatically search, scrape, extract, index, download large amounts of data, or otherwise disrupt the Platform is not allowed unless explicitly permitted by Us through APIs.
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
    x-probed: https://tracxn.com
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
name: Tracxn
provenance_date: '2026-11-10'
provider_name: Tracxn
provider_slug: tracxn
slug: tracxn-ai-preferences
source_date: '2026-11-10'
source_filename: tracxn-ai-preferences.yml
source_heading: AI Preferences
source_page: https://tracxn.com/termsofuse
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Tracxn\naid: tracxn\nurl: https://tracxn.com/termsofuse\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: The use of web crawlers, robots, spiders, or any automated methods to continuously or automatically search,\n    scrape, extract, index, download large amounts of data, or otherwise disrupt the Platform is not allowed unless\n    explicitly permitted by Us through APIs.\nagent_purchases:\n  stance:\
  \ unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://tracxn.com\n"
source_yaml_url: https://artifacts.apis.io/tracxn/ai-preferences/tracxn-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from Tracxn's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Cloud Saas
- Market Intelligence
- Private Markets
- Venture Capital
- Startups
- Company Data
- Investor
- Funding
---
