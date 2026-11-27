---
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: conditional
    text: use our website to collect or use information, including, without limitation, email addresses, screen names or other identifiers, by deceit (such as phishing,internet scamming, password robbery, spearing, scraping and harvesting)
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
    x-probed: https://www.thameswater.co.uk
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
name: Thames Water
provenance_date: '2026-11-10'
provider_name: Thames Water
provider_slug: thames-water
slug: thames-water-ai-preferences
source_date: '2026-11-10'
source_filename: thames-water-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.thameswater.co.uk/legal/terms-and-conditions
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Thames Water\naid: thames-water\nurl: https://www.thameswater.co.uk/legal/terms-and-conditions\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: conditional\n  text: use our website to collect or use information, including, without limitation, email addresses, screen names\n    or other identifiers, by deceit (such as phishing,internet scamming, password robbery, spearing, scraping and\n    harvesting)\nagent_purchases:\n\
  \  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://www.thameswater.co.uk\n"
source_yaml_url: https://artifacts.apis.io/thames-water/ai-preferences/thames-water-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from Thames Water's own page on 2026-11-10.
synthetic: false
tags:
- Water
- Wastewater
- Utilities
- Billing
- Customer Service
- Business Services
- Property Searches
---
