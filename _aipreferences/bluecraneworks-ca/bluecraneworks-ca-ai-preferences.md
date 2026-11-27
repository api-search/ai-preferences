---
claim_count: 3
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: You may not attempt to scrape data, reverse-engineer the offline-sync technology, or introduce malware to the system.
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: allowed
    text: Our Smart Scan feature uses AI to assist in data entry.
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: true
    llms_txt_url: https://bluecraneworks.ca/llms.txt
    x-probed: https://bluecraneworks.ca
  train_ai:
    stance: prohibited
    text: Data is processed instantly and is never stored or trained on by the AI engine.
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Blue Crane Works
provenance_date: '2026-11-09'
provider_name: Blue Crane Works
provider_slug: bluecraneworks-ca
slug: bluecraneworks-ca-ai-preferences
source_date: '2026-11-09'
source_filename: bluecraneworks-ca-ai-preferences.yml
source_heading: AI Preferences
source_page: https://bluecraneworks.ca/terms.html
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Blue Crane Works\naid: bluecraneworks-ca\nurl: https://bluecraneworks.ca/terms.html\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: Data is processed instantly and is never stored or trained on by the AI engine.\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: allowed\n  text: Our Smart Scan feature uses AI to assist in data entry.\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: You may not attempt to scrape data, reverse-engineer the offline-sync technology, or introduce malware to\n    the system.\nagent_purchases:\n\
  \  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: true\n  ai_txt_url: null\n  llms_txt_url: https://bluecraneworks.ca/llms.txt\n  x-probed: https://bluecraneworks.ca\n"
source_yaml_url: https://artifacts.apis.io/bluecraneworks-ca/ai-preferences/bluecraneworks-ca-ai-preferences.yml
stated_fields:
- train_ai
- ai_use
- agent_actions
summary_line: 3 quoted statements, read from Blue Crane Works's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Digital Agency
- Web Development
- Managed Service
- SEO
- AI Integration
---
