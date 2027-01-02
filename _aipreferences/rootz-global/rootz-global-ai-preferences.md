---
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: You agree not to abuse the scanner by automated mass-scanning, scraping results, or using it to harass or defame other websites.
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: allowed
    text: When you ask an AI about us, it can access verified first-party data — not scraped web pages — with cryptographic proof of origin.
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: https://rootz.global/llms.txt
    x-probed: https://rootz.global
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
name: rootz-global
provenance_date: '2026-11-10'
provider_name: rootz-global
provider_slug: rootz-global
slug: rootz-global-ai-preferences
source_date: '2026-11-10'
source_filename: rootz-global-ai-preferences.yml
source_heading: AI Preferences
source_page: https://rootz.global/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: rootz-global\naid: rootz-global\nurl: https://rootz.global/terms\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: allowed\n  text: When you ask an AI about us, it can access verified first-party data — not scraped web pages — with cryptographic\n    proof of origin.\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: You agree not to abuse the scanner by automated mass-scanning, scraping results, or using it to harass or\n    defame other websites.\nagent_purchases:\n \
  \ stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://rootz.global/llms.txt\n  x-probed: https://rootz.global\n"
source_yaml_url: https://artifacts.apis.io/rootz-global/ai-preferences/rootz-global-ai-preferences.yml
stated_fields:
- ai_use
- agent_actions
summary_line: 2 quoted statements, read from rootz-global's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Artificial Intelligence
- Quality
- Data Ownership
- Confidential Computing
---
