---
claim_count: 3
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
    text: AI features are opt-in and require your explicit consent before processing each document
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: https://addsign.io/llms.txt
    x-probed: https://addsign.io
  train_ai:
    stance: prohibited
    text: Processed data is used only to provide the requested feature and is not used to train AI models
  train_genai:
    stance: prohibited
    text: Processed data is used only to provide the requested feature and is not used to train AI models
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: AddSign
provenance_date: '2026-11-09'
provider_name: AddSign
provider_slug: addsign-io
slug: addsign-io-ai-preferences
source_date: '2026-11-09'
source_filename: addsign-io-ai-preferences.yml
source_heading: AI Preferences
source_page: https://addsign.io/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: AddSign\naid: addsign-io\nurl: https://addsign.io/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: Processed data is used only to provide the requested feature and is not used to train AI models\ntrain_genai:\n  stance: prohibited\n  text: Processed data is used only to provide the requested feature and is not used to train AI models\nai_use:\n  stance: conditional\n  text: AI features are opt-in and require your explicit consent before processing each document\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: unstated\n  text: null\nagent_purchases:\n\
  \  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://addsign.io/llms.txt\n  x-probed: https://addsign.io\n"
source_yaml_url: https://artifacts.apis.io/addsign-io/ai-preferences/addsign-io-ai-preferences.yml
stated_fields:
- train_ai
- train_genai
- ai_use
summary_line: 3 quoted statements, read from AddSign's own page on 2026-11-09.
synthetic: false
tags:
- E-Signature
- Small Business
- AI Document Analysis
- DocuSign Alternative
- Free Plan
---
