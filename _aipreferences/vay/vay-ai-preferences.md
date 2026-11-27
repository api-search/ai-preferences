---
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: using any robot, spider, scraper, or other automated means to access Vay’s mobile app for any purpose without our express written permission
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
    llms_txt_url: https://vay.io/llms.txt
    x-probed: https://vay.io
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
name: Vay
provenance_date: '2026-11-10'
provider_name: Vay
provider_slug: vay
slug: vay-ai-preferences
source_date: '2026-11-10'
source_filename: vay-ai-preferences.yml
source_heading: AI Preferences
source_page: https://vay.io/legal/terms-and-conditions-for-customers-web/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Vay\naid: vay\nurl: https://vay.io/legal/terms-and-conditions-for-customers-web/\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\n  truncated: true\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: using any robot, spider, scraper, or other automated means to access Vay’s mobile app for any purpose without\n    our express written permission\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals:\
  \ false\n  ai_txt_url: null\n  llms_txt_url: https://vay.io/llms.txt\n  x-probed: https://vay.io\n"
source_yaml_url: https://artifacts.apis.io/vay/ai-preferences/vay-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from Vay's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Mobility
- Teledriving
- Remote Driving
- Car Rental
- Automotive
- Transportation
---
