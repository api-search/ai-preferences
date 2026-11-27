---
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: You will not access, use, or copy any portion of the Site or Content, through the use of indexing agents, spiders, scrapers, bots, web crawlers, or other automated devices or mechanisms.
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
    x-probed: https://sickbay.com
  train_ai:
    stance: prohibited
    text: You will not engage in data mining or similar data gathering or extraction activities from the Site.
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Medical Informatics
provenance_date: '2026-11-10'
provider_name: Medical Informatics
provider_slug: medical-informatics
slug: medical-informatics-ai-preferences
source_date: '2026-11-10'
source_filename: medical-informatics-ai-preferences.yml
source_heading: AI Preferences
source_page: https://sickbay.com/terms-of-use/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Medical Informatics\naid: medical-informatics\nurl: https://sickbay.com/terms-of-use/\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: You will not engage in data mining or similar data gathering or extraction activities from the Site.\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: You will not access, use, or copy any portion of the Site or Content, through the use of indexing agents,\n    spiders, scrapers, bots, web crawlers, or other automated\
  \ devices or mechanisms.\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://sickbay.com\n"
source_yaml_url: https://artifacts.apis.io/medical-informatics/ai-preferences/medical-informatics-ai-preferences.yml
stated_fields:
- train_ai
- agent_actions
summary_line: 2 quoted statements, read from Medical Informatics's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Healthcare
- Medical Devices
- Patient Monitoring
- Clinical Informatics
- Predictive Analytics
- Remote Patient Monitoring
- Digital Health
---
