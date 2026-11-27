---
api_specs:
- filename: phone-inc-openapi-generated.yml
  format: yaml
  label: Phone Inc API
  slug: phone-inc-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/phone-inc/openapi/_ae-authored/phone-inc-openapi-generated.yml
claim_count: 3
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: Our API lets you manage your account, configure routing, and receive webhooks – but it cannot start an outbound call for you.
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: conditional
    text: AI features process your content only to deliver the service to you.
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: https://www.phone.inc/llms.txt
    x-probed: https://www.phone.inc
  train_ai:
    stance: prohibited
    text: We do not use your call recordings, transcriptions, voicemails, or other communications content to train AI models.
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Phone Inc
provenance_date: '2026-11-10'
provider_name: Phone Inc
provider_slug: phone-inc
slug: phone-inc-ai-preferences
source_date: '2026-11-10'
source_filename: phone-inc-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.phone.inc/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Phone Inc\naid: phone-inc\nurl: https://www.phone.inc/terms\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: We do not use your call recordings, transcriptions, voicemails, or other communications content to train\n    AI models.\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: conditional\n  text: AI features process your content only to deliver the service to you.\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: Our API lets you manage your account, configure routing, and receive webhooks – but it cannot start an outbound\n\
  \    call for you.\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://www.phone.inc/llms.txt\n  x-probed: https://www.phone.inc\n"
source_yaml_url: https://artifacts.apis.io/phone-inc/ai-preferences/phone-inc-ai-preferences.yml
stated_fields:
- train_ai
- ai_use
- agent_actions
summary_line: 3 quoted statements, read from Phone Inc's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Communications
- Cloud
- Business
---
