---
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: engage in any automated use of the system, such as using scripts to send comments or messages, or using any data mining, robots, or similar data gathering and extraction tools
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
    x-probed: https://gradienthealth.io
  train_ai:
    stance: allowed
    text: Customer may use the Gradient Data Customer downloads from the Service to develop, train, validate, and commercialize Customer’s machine learning models and other technology
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Gradient Health
provenance_date: '2026-11-09'
provider_name: Gradient Health
provider_slug: gradient-health
slug: gradient-health-ai-preferences
source_date: '2026-11-09'
source_filename: gradient-health-ai-preferences.yml
source_heading: AI Preferences
source_page: https://gradienthealth.io/terms-of-use
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Gradient Health\naid: gradient-health\nurl: https://gradienthealth.io/terms-of-use\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: allowed\n  text: Customer may use the Gradient Data Customer downloads from the Service to develop, train, validate, and\n    commercialize Customer’s machine learning models and other technology\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: engage in any automated use of the system, such as using scripts to send comments or messages,\
  \ or using\n    any data mining, robots, or similar data gathering and extraction tools\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://gradienthealth.io\n"
source_yaml_url: https://artifacts.apis.io/gradient-health/ai-preferences/gradient-health-ai-preferences.yml
stated_fields:
- train_ai
- agent_actions
summary_line: 2 quoted statements, read from Gradient Health's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Medical Imaging
- Healthcare Data
- Health AI
- DICOM
- Machine Learning
- Data Platform
- Radiology
---
