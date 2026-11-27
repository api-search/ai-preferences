---
api_specs:
- filename: arpi-ai-authentication-api-openapi.yml
  format: yaml
  label: ARPI Inc. Authentication API
  slug: arpi-ai-authentication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/arpi-ai/openapi/arpi-ai-authentication-api-openapi.yml
- filename: arpi-ai-diag-api-openapi.yml
  format: yaml
  label: ARPI Inc. Diag API
  slug: arpi-ai-diag-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/arpi-ai/openapi/arpi-ai-diag-api-openapi.yml
claim_count: 1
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
    stance: unstated
    text: null
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: null
    x-probed: https://arpi.ai
  train_ai:
    stance: conditional
    text: The Company may utilize only non-identifiable ECG waveform data and service usage logs, processed to ensure that individuals cannot be identified, for the purposes of service improvement, AI model performance enhancement, and academic research.
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: ARPI Inc.
provenance_date: '2026-11-09'
provider_name: ARPI Inc.
provider_slug: arpi-ai
slug: arpi-ai-ai-preferences
source_date: '2026-11-09'
source_filename: arpi-ai-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.arpi.ai/en/terms/terms-of-use
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: ARPI Inc.\naid: arpi-ai\nurl: https://www.arpi.ai/en/terms/terms-of-use\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\n  truncated: true\ntrain_ai:\n  stance: conditional\n  text: The Company may utilize only non-identifiable ECG waveform data and service usage logs, processed to ensure\n    that individuals cannot be identified, for the purposes of service improvement, AI model performance enhancement,\n    and academic research.\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: unstated\n  text: null\nagent_purchases:\n\
  \  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://arpi.ai\n"
source_yaml_url: https://artifacts.apis.io/arpi-ai/ai-preferences/arpi-ai-ai-preferences.yml
stated_fields:
- train_ai
summary_line: 1 quoted statement, read from ARPI Inc.'s own page on 2026-11-09.
synthetic: false
tags:
- Medical AI
- Healthcare
- ECG
- Diagnostics
- Artificial Intelligence
---
