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
    text: processing Customer Data with the third-party AI and other service providers described in the Privacy Policy
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: true
    llms_txt_url: https://chipp.ai/llms.txt
    x-probed: https://chipp.ai
  train_ai:
    stance: conditional
    text: Chipp.ai does not use Customer Data to train AI models unless Customer has given explicit consent and the law permits it.
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: chipp-ai
provenance_date: '2026-11-09'
provider_name: chipp-ai
provider_slug: chipp-ai
slug: chipp-ai-ai-preferences
source_date: '2026-11-09'
source_filename: chipp-ai-ai-preferences.yml
source_heading: AI Preferences
source_page: https://chipp.ai/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: chipp-ai\naid: chipp-ai\nurl: https://chipp.ai/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: conditional\n  text: Chipp.ai does not use Customer Data to train AI models unless Customer has given explicit consent and the\n    law permits it.\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: allowed\n  text: processing Customer Data with the third-party AI and other service providers described in the Privacy Policy\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: unstated\n  text: null\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header:\
  \ false\n  content_signals: true\n  ai_txt_url: null\n  llms_txt_url: https://chipp.ai/llms.txt\n  x-probed: https://chipp.ai\n"
source_yaml_url: https://artifacts.apis.io/chipp-ai/ai-preferences/chipp-ai-ai-preferences.yml
stated_fields:
- train_ai
- ai_use
summary_line: 2 quoted statements, read from chipp-ai's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Artificial Intelligence
- Automation
- Software-as-a-Service
- HIPAA
- SOC 2
---
