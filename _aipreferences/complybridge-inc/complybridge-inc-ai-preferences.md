---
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
    llms_txt_url: https://complybridge.xyz/llms.txt
    x-probed: https://complybridge.xyz
  train_ai:
    stance: conditional
    text: ComplyBridge will not use Customer Data or identifiable AI Outputs to train general-purpose machine learning models without Customer's consent or unless otherwise agreed in writing.
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: ComplyBridge
provenance_date: '2026-11-09'
provider_name: ComplyBridge
provider_slug: complybridge-inc
slug: complybridge-inc-ai-preferences
source_date: '2026-11-09'
source_filename: complybridge-inc-ai-preferences.yml
source_heading: AI Preferences
source_page: https://complybridge.xyz/legal/terms-of-service
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: ComplyBridge\naid: complybridge-inc\nurl: https://complybridge.xyz/legal/terms-of-service\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: conditional\n  text: ComplyBridge will not use Customer Data or identifiable AI Outputs to train general-purpose machine learning\n    models without Customer's consent or unless otherwise agreed in writing.\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: unstated\n  text: null\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header:\
  \ false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://complybridge.xyz/llms.txt\n  x-probed: https://complybridge.xyz\n"
source_yaml_url: https://artifacts.apis.io/complybridge-inc/ai-preferences/complybridge-inc-ai-preferences.yml
stated_fields:
- train_ai
summary_line: 1 quoted statement, read from ComplyBridge's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Compliance
- RegTech
- Financial Services
- MiCA
- PSD2
- GDPR
- AML
- KYB
- Governance Risk and Compliance
---
