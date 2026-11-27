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
    stance: conditional
    text: solo los procesa para prestar las funciones que el usuario solicita
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: null
    x-probed: https://axenomia.cl
  train_ai:
    stance: prohibited
    text: AxenomIA no adquiere ningún derecho sobre ellos, no los publica, no los vende ni los usa para entrenar modelos de inteligencia artificial
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: axenomia-cl
provenance_date: '2026-11-09'
provider_name: axenomia-cl
provider_slug: axenomia-cl
slug: axenomia-cl-ai-preferences
source_date: '2026-11-09'
source_filename: axenomia-cl-ai-preferences.yml
source_heading: AI Preferences
source_page: https://axenomia.cl/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: axenomia-cl\naid: axenomia-cl\nurl: https://axenomia.cl/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: AxenomIA no adquiere ningún derecho sobre ellos, no los publica, no los vende ni los usa para entrenar modelos\n    de inteligencia artificial\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: conditional\n  text: solo los procesa para prestar las funciones que el usuario solicita\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: unstated\n  text: null\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header:\
  \ false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://axenomia.cl\n"
source_yaml_url: https://artifacts.apis.io/axenomia-cl/ai-preferences/axenomia-cl-ai-preferences.yml
stated_fields:
- train_ai
- ai_use
summary_line: 2 quoted statements, read from axenomia-cl's own page on 2026-11-09.
synthetic: false
tags:
- Company
---
