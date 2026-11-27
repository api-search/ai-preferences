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
    text: The Platform may use Third-Party AI Models to provide the AI features and functionality. You acknowledge and understand that your use of such AI features and functionality will be governed by the terms and conditions of third parties that provide such Third-Party AI Models
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: true
    llms_txt_url: https://gowindmill.com/llms.txt
    x-probed: https://gowindmill.com
  train_ai:
    stance: conditional
    text: Windmill may train, retrain, fine-tune, or otherwise optimize machine learning models that are part of the Platform using anonymized Customer Data or Aggregate Data to support common capabilities
  train_genai:
    stance: prohibited
    text: Windmill shall not use Customer Data to train, fine-tune, or otherwise develop any foundational or general-purpose artificial intelligence models.
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Windmill
provenance_date: '2026-11-09'
provider_name: Windmill
provider_slug: gowindmill-com
slug: gowindmill-com-ai-preferences
source_date: '2026-11-09'
source_filename: gowindmill-com-ai-preferences.yml
source_heading: AI Preferences
source_page: https://gowindmill.com/legal/terms-of-service/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Windmill\naid: gowindmill-com\nurl: https://gowindmill.com/legal/terms-of-service/\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: conditional\n  text: Windmill may train, retrain, fine-tune, or otherwise optimize machine learning models that are part of the\n    Platform using anonymized Customer Data or Aggregate Data to support common capabilities\ntrain_genai:\n  stance: prohibited\n  text: Windmill shall not use Customer Data to train, fine-tune, or otherwise develop any foundational or general-purpose\n    artificial intelligence models.\nai_use:\n  stance: conditional\n  text: The Platform may use\
  \ Third-Party AI Models to provide the AI features and functionality. You acknowledge\n    and understand that your use of such AI features and functionality will be governed by the terms and conditions\n    of third parties that provide such Third-Party AI Models\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: unstated\n  text: null\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: true\n  ai_txt_url: null\n  llms_txt_url: https://gowindmill.com/llms.txt\n  x-probed: https://gowindmill.com\n"
source_yaml_url: https://artifacts.apis.io/gowindmill-com/ai-preferences/gowindmill-com-ai-preferences.yml
stated_fields:
- train_ai
- train_genai
- ai_use
summary_line: 3 quoted statements, read from Windmill's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Artificial Intelligence
- Performance Management
- Human Resources
- Software-as-a-Service
---
