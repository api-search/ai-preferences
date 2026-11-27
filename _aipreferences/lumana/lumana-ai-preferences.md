---
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: use any software, script, code, device, crawler, robot, or other means not provided by Supplier or Company to access the Monitoring Services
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
    llms_txt_url: https://www.lumana.ai/llms.txt
    x-probed: https://lumana.ai
  train_ai:
    stance: conditional
    text: to internally develop and improve its and its Affiliates’ products and services
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Lumana
provenance_date: '2026-11-09'
provider_name: Lumana
provider_slug: lumana
slug: lumana-ai-preferences
source_date: '2026-11-09'
source_filename: lumana-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.lumana.ai/terms-of-use
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Lumana\naid: lumana\nurl: https://www.lumana.ai/terms-of-use\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: conditional\n  text: to internally develop and improve its and its Affiliates’ products and services\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: use any software, script, code, device, crawler, robot, or other means not provided by Supplier or Company\n    to access the Monitoring Services\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n \
  \ aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://www.lumana.ai/llms.txt\n  x-probed: https://lumana.ai\n"
source_yaml_url: https://artifacts.apis.io/lumana/ai-preferences/lumana-ai-preferences.yml
stated_fields:
- train_ai
- agent_actions
summary_line: 2 quoted statements, read from Lumana's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Video Security
- Artificial Intelligence
- Computer Vision
- Physical Security
- Surveillance
- Video Management
- Access Control
---
