---
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: use software or automated agents or scripts to produce multiple accounts on the Platform, or to generate automated searches, requests, or queries to (or to strip, scrape, or mine data from) the Platform
  agent_onboarding:
    stance: prohibited
    text: use software or automated agents or scripts to produce multiple accounts on the Platform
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
    llms_txt_url: https://safely.com/llms.txt
    x-probed: https://safely.com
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
name: Safely
provenance_date: '2026-11-10'
provider_name: Safely
provider_slug: safely
slug: safely-ai-preferences
source_date: '2026-11-10'
source_filename: safely-ai-preferences.yml
source_heading: AI Preferences
source_page: https://safely.com/terms-of-service/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Safely\naid: safely\nurl: https://safely.com/terms-of-service/\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\n  truncated: true\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: prohibited\n  text: use software or automated agents or scripts to produce multiple accounts on the Platform\nagent_actions:\n  stance: prohibited\n  text: use software or automated agents or scripts to produce multiple accounts on the Platform, or to generate\n    automated searches, requests, or queries to (or to strip, scrape, or mine\
  \ data from) the Platform\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://safely.com/llms.txt\n  x-probed: https://safely.com\n"
source_yaml_url: https://artifacts.apis.io/safely/ai-preferences/safely-ai-preferences.yml
stated_fields:
- agent_onboarding
- agent_actions
summary_line: 2 quoted statements, read from Safely's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Insurance
- Insurtech
- Short-Term Rental
- Vacation Rentals
- Guest Screening
- Travel Insurance
- Property Management
---
