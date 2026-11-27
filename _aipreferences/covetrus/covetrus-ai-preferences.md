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
    stance: prohibited
    text: shall not, directly or indirectly, upload, transmit, share, or transfer such data to any third party, AI service, or technical environment intended for or capable of performing model training or inference
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: https://covetrus.com/llms.txt
    x-probed: https://covetrus.com
  train_ai:
    stance: prohibited
    text: shall not be used by Client and Member Practices for the purpose of training, fine-tuning, benchmarking, or otherwise developing any artificial intelligence or machine models.
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Covetrus
provenance_date: '2026-11-09'
provider_name: Covetrus
provider_slug: covetrus
slug: covetrus-ai-preferences
source_date: '2026-11-09'
source_filename: covetrus-ai-preferences.yml
source_heading: AI Preferences
source_page: https://covetrus.com/legal/terms-of-service/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Covetrus\naid: covetrus\nurl: https://covetrus.com/legal/terms-of-service/\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: shall not be used by Client and Member Practices for the purpose of training, fine-tuning, benchmarking,\n    or otherwise developing any artificial intelligence or machine models.\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: prohibited\n  text: shall not, directly or indirectly, upload, transmit, share, or transfer such data to any third party, AI\n    service, or technical environment intended for or capable of performing model training or\
  \ inference\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: unstated\n  text: null\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://covetrus.com/llms.txt\n  x-probed: https://covetrus.com\n"
source_yaml_url: https://artifacts.apis.io/covetrus/ai-preferences/covetrus-ai-preferences.yml
stated_fields:
- train_ai
- ai_use
summary_line: 2 quoted statements, read from Covetrus's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Veterinary
- Software
- Pharmacy
- Client Communication
---
