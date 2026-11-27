---
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: conditional
    text: Use any robot, spider, crawler, scraper, script, browser extension, offline reader or other automated means or interface not authorized by us to access the Products or Services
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
    x-probed: https://www.breville.com
  train_ai:
    stance: prohibited
    text: Use any robot, spider, crawler, scraper, script, browser extension, offline reader or other automated means or interface not authorized by us to access the Products or Services, extract data, train artificial intelligence or machine learning models
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Breville Group
provenance_date: '2026-11-09'
provider_name: Breville Group
provider_slug: breville-group
slug: breville-group-ai-preferences
source_date: '2026-11-09'
source_filename: breville-group-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.breville.com/en-us/legal/terms-of-use-and-sale
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Breville Group\naid: breville-group\nurl: https://www.breville.com/en-us/legal/terms-of-use-and-sale\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\n  truncated: true\ntrain_ai:\n  stance: prohibited\n  text: Use any robot, spider, crawler, scraper, script, browser extension, offline reader or other automated means\n    or interface not authorized by us to access the Products or Services, extract data, train artificial intelligence\n    or machine learning models\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance:\
  \ conditional\n  text: Use any robot, spider, crawler, scraper, script, browser extension, offline reader or other automated means\n    or interface not authorized by us to access the Products or Services\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://www.breville.com\n"
source_yaml_url: https://artifacts.apis.io/breville-group/ai-preferences/breville-group-ai-preferences.yml
stated_fields:
- train_ai
- agent_actions
summary_line: 2 quoted statements, read from Breville Group's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Kitchen Appliances
- Consumer Electronics
- Coffee
- Espresso
- Retail
- E-Commerce
- Australia
- ASX
---
