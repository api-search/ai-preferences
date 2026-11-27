---
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: unstated
    text: null
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: allowed
    text: Producing proposed treatment plans, including through automated and AI-assisted analysis of patient data, for review, amendment and approval by the treating dentist.
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: null
    x-probed: https://01health.ai
  train_ai:
    stance: allowed
    text: Improving and developing our products and services, including training and refining AI and automated tools used in treatment planning and aligner manufacturing.
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: 01health
provenance_date: '2026-11-09'
provider_name: 01health
provider_slug: 01health
slug: 01health-ai-preferences
source_date: '2026-11-09'
source_filename: 01health-ai-preferences.yml
source_heading: AI Preferences
source_page: https://01health.ai/us/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: 01health\naid: 01health\nurl: https://01health.ai/us/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\n  truncated: true\ntrain_ai:\n  stance: allowed\n  text: Improving and developing our products and services, including training and refining AI and automated tools\n    used in treatment planning and aligner manufacturing.\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: allowed\n  text: Producing proposed treatment plans, including through automated and AI-assisted analysis of patient data,\n    for review, amendment and approval by the treating dentist.\nagent_onboarding:\n  stance: unstated\n  text:\
  \ null\nagent_actions:\n  stance: unstated\n  text: null\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://01health.ai\n"
source_yaml_url: https://artifacts.apis.io/01health/ai-preferences/01health-ai-preferences.yml
stated_fields:
- train_ai
- ai_use
summary_line: 2 quoted statements, read from 01health's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Health
- Healthcare
- Dental
- Clinical
- Digital Health
- Specialist Care
- Sleep Medicine
- Orthodontics
---
