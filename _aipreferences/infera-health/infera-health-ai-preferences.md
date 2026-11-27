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
    text: The Services include AI Features that generate Output Content from Input Data.
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: https://infera.com/llms.txt
    x-probed: https://inferahealth.com
  train_ai:
    stance: conditional
    text: Infera may compile Aggregated Statistics and create De-identified Data, including from Customer Content, and may use them to operate, analyze, and improve its products and services, including to train, fine-tune, and improve Infera's artificial intelligence and machine learning models.
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Infera Health
provenance_date: '2026-11-09'
provider_name: Infera Health
provider_slug: infera-health
slug: infera-health-ai-preferences
source_date: '2026-11-09'
source_filename: infera-health-ai-preferences.yml
source_heading: AI Preferences
source_page: https://infera.com/docs/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Infera Health\naid: infera-health\nurl: https://infera.com/docs/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\n  truncated: true\ntrain_ai:\n  stance: conditional\n  text: Infera may compile Aggregated Statistics and create De-identified Data, including from Customer Content,\n    and may use them to operate, analyze, and improve its products and services, including to train, fine-tune,\n    and improve Infera's artificial intelligence and machine learning models.\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: allowed\n  text: The Services include AI Features that generate Output Content from Input\
  \ Data.\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: unstated\n  text: null\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://infera.com/llms.txt\n  x-probed: https://inferahealth.com\n"
source_yaml_url: https://artifacts.apis.io/infera-health/ai-preferences/infera-health-ai-preferences.yml
stated_fields:
- train_ai
- ai_use
summary_line: 2 quoted statements, read from Infera Health's own page on 2026-11-09.
synthetic: false
tags:
- Compliance
- Medical Devices
- Artificial Intelligence
- Software
- Risk Management
- Verification
- Release Management
- Document Control
---
