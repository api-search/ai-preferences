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
    text: This license includes the right to run Customer Data through software and artificial intelligence models in order to provide the Acelab Services
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: null
    x-probed: https://www.acelabusa.com
  train_ai:
    stance: allowed
    text: This license includes the right to run Customer Data through software and artificial intelligence models in order to provide the Acelab Services and to test, validate, and improve the performance of the artificial intelligence models
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Acelab
provenance_date: '2026-11-09'
provider_name: Acelab
provider_slug: acelab
slug: acelab-ai-preferences
source_date: '2026-11-09'
source_filename: acelab-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.acelabusa.com/terms-of-use
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Acelab\naid: acelab\nurl: https://www.acelabusa.com/terms-of-use\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: allowed\n  text: This license includes the right to run Customer Data through software and artificial intelligence models\n    in order to provide the Acelab Services and to test, validate, and improve the performance of the artificial\n    intelligence models\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: allowed\n  text: This license includes the right to run Customer Data through software and artificial intelligence models\n    in order to provide the Acelab Services\nagent_onboarding:\n\
  \  stance: unstated\n  text: null\nagent_actions:\n  stance: unstated\n  text: null\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://www.acelabusa.com\n"
source_yaml_url: https://artifacts.apis.io/acelab/ai-preferences/acelab-ai-preferences.yml
stated_fields:
- train_ai
- ai_use
summary_line: 2 quoted statements, read from Acelab's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Construction
- Architecture
- Building Materials
- Design
- Sustainability
- Product Data
- AECO
- Revit
- Specification
---
