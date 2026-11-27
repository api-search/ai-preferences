---
claim_count: 3
description: ''
doc:
  agent_actions:
    stance: conditional
    text: Use automated tools, bots, or scripts to access the Service in a manner that imposes unreasonable load on our systems;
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
    content_signals: true
    llms_txt_url: https://beket.ai/llms.txt
    x-probed: https://beket.ai
  train_ai:
    stance: prohibited
    text: We do not use your Content or data to train, fine-tune, or develop our own AI models or those of any third party.
  train_genai:
    stance: prohibited
    text: We do not use your Content or data to train, fine-tune, or develop our own AI models or those of any third party.
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Beket AI
provenance_date: '2026-11-09'
provider_name: Beket AI
provider_slug: beket-ai
slug: beket-ai-ai-preferences
source_date: '2026-11-09'
source_filename: beket-ai-ai-preferences.yml
source_heading: AI Preferences
source_page: https://beket.ai/terms/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Beket AI\naid: beket-ai\nurl: https://beket.ai/terms/\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: We do not use your Content or data to train, fine-tune, or develop our own AI models or those of any third\n    party.\ntrain_genai:\n  stance: prohibited\n  text: We do not use your Content or data to train, fine-tune, or develop our own AI models or those of any third\n    party.\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: conditional\n  text: Use automated tools, bots, or scripts to access the Service in\
  \ a manner that imposes unreasonable load on\n    our systems;\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: true\n  ai_txt_url: null\n  llms_txt_url: https://beket.ai/llms.txt\n  x-probed: https://beket.ai\n"
source_yaml_url: https://artifacts.apis.io/beket-ai/ai-preferences/beket-ai-ai-preferences.yml
stated_fields:
- train_ai
- train_genai
- agent_actions
summary_line: 3 quoted statements, read from Beket AI's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Artificial Intelligence
- Brands
- Monitoring
- Analytics
---
