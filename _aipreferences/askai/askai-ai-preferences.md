---
api_specs:
- filename: askai-openapi-generated.yml
  format: yaml
  label: AskAI API
  slug: askai-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/askai/openapi/_ae-authored/askai-openapi-generated.yml
- filename: askai-gptfy-api-api-openapi.yml
  format: yaml
  label: GPTfy GPTfy API
  slug: askai-gptfy-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/askai/openapi/askai-gptfy-api-api-openapi.yml
- filename: askai-chat-completions-api-openapi.yml
  format: yaml
  label: GPTfy Chat Completions API
  slug: askai-chat-completions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/askai/openapi/askai-chat-completions-api-openapi.yml
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: conditional
    text: Use any automated system, such as "bots," "spiders," or "offline readers," to access the Service in a manner that sends more request messages to our servers than a human can reasonably produce in the same period by using a conventional web browser, without our express prior written permission.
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
    x-probed: https://askai.free
  train_ai:
    stance: conditional
    text: we may review or audit uploaded images and generated Output, including a randomly selected sample, whether automatically or by our team, to detect abuse, enforce our policies, and improve and train the safety, quality, and accuracy of the Service.
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: GPTfy
provenance_date: '2026-11-09'
provider_name: GPTfy
provider_slug: askai
slug: askai-ai-preferences
source_date: '2026-11-09'
source_filename: askai-ai-preferences.yml
source_heading: AI Preferences
source_page: https://askai.free/terms-of-service
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: GPTfy\naid: askai\nurl: https://askai.free/terms-of-service\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: conditional\n  text: we may review or audit uploaded images and generated Output, including a randomly selected sample, whether\n    automatically or by our team, to detect abuse, enforce our policies, and improve and train the safety, quality,\n    and accuracy of the Service.\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: conditional\n  text: Use any automated system, such as\
  \ \"bots,\" \"spiders,\" or \"offline readers,\" to access the Service in a manner\n    that sends more request messages to our servers than a human can reasonably produce in the same period by using\n    a conventional web browser, without our express prior written permission.\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://askai.free\n"
source_yaml_url: https://artifacts.apis.io/askai/ai-preferences/askai-ai-preferences.yml
stated_fields:
- train_ai
- agent_actions
summary_line: 2 quoted statements, read from GPTfy's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Artificial Intelligence
- Language-Model
- Platform
---
