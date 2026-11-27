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
    llms_txt_url: https://evroc.com/llms.txt
    x-probed: https://evroc.com
  train_ai:
    stance: conditional
    text: evroc shall not implement any change to a Service that materially alters or affects the use of Customer Content for training, model improvement or product development, without the Customer's prior consent.
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: evroc
provenance_date: '2026-11-09'
provider_name: evroc
provider_slug: evroc
slug: evroc-ai-preferences
source_date: '2026-11-09'
source_filename: evroc-ai-preferences.yml
source_heading: AI Preferences
source_page: https://evroc.com/legal/general-terms-and-conditions/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: evroc\naid: evroc\nurl: https://evroc.com/legal/general-terms-and-conditions/\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: conditional\n  text: evroc shall not implement any change to a Service that materially alters or affects the use of Customer\n    Content for training, model improvement or product development, without the Customer's prior consent.\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: unstated\n  text: null\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n\
  \  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://evroc.com/llms.txt\n  x-probed: https://evroc.com\n"
source_yaml_url: https://artifacts.apis.io/evroc/ai-preferences/evroc-ai-preferences.yml
stated_fields:
- train_ai
summary_line: 1 quoted statement, read from evroc's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Cloud Computing
- Sovereign Cloud
- Infrastructure
- Object Storage
- Compute
- AI Infrastructure
- GPU
- Europe
- Infrastructure-as-a-Service
---
