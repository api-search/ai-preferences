---
api_specs:
- filename: eztexting-com-blocks-api-openapi.yml
  format: yaml
  label: EZ Texting Blocks API
  slug: eztexting-com-blocks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/eztexting-com/openapi/eztexting-com-blocks-api-openapi.yml
- filename: eztexting-com-contact-fields-api-openapi.yml
  format: yaml
  label: EZ Texting Contact Fields API
  slug: eztexting-com-contact-fields-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/eztexting-com/openapi/eztexting-com-contact-fields-api-openapi.yml
- filename: eztexting-com-contact-groups-api-openapi.yml
  format: yaml
  label: EZ Texting Contact Groups API
  slug: eztexting-com-contact-groups-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/eztexting-com/openapi/eztexting-com-contact-groups-api-openapi.yml
- filename: eztexting-com-contacts-api-openapi.yml
  format: yaml
  label: EZ Texting Contacts API
  slug: eztexting-com-contacts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/eztexting-com/openapi/eztexting-com-contacts-api-openapi.yml
- filename: eztexting-com-conversations-api-openapi.yml
  format: yaml
  label: EZ Texting Conversations API
  slug: eztexting-com-conversations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/eztexting-com/openapi/eztexting-com-conversations-api-openapi.yml
- filename: eztexting-com-credits-api-openapi.yml
  format: yaml
  label: EZ Texting Credits API
  slug: eztexting-com-credits-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/eztexting-com/openapi/eztexting-com-credits-api-openapi.yml
- filename: eztexting-com-keywords-api-openapi.yml
  format: yaml
  label: EZ Texting Keywords API
  slug: eztexting-com-keywords-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/eztexting-com/openapi/eztexting-com-keywords-api-openapi.yml
- filename: eztexting-com-media-files-api-openapi.yml
  format: yaml
  label: EZ Texting Media Files API
  slug: eztexting-com-media-files-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/eztexting-com/openapi/eztexting-com-media-files-api-openapi.yml
- filename: eztexting-com-message-reports-api-openapi.yml
  format: yaml
  label: EZ Texting Message Reports API
  slug: eztexting-com-message-reports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/eztexting-com/openapi/eztexting-com-message-reports-api-openapi.yml
- filename: eztexting-com-message-templates-api-openapi.yml
  format: yaml
  label: EZ Texting Message Templates API
  slug: eztexting-com-message-templates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/eztexting-com/openapi/eztexting-com-message-templates-api-openapi.yml
- filename: eztexting-com-messages-api-openapi.yml
  format: yaml
  label: EZ Texting Messages API
  slug: eztexting-com-messages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/eztexting-com/openapi/eztexting-com-messages-api-openapi.yml
- filename: eztexting-com-tokens-api-openapi.yml
  format: yaml
  label: EZ Texting Tokens API
  slug: eztexting-com-tokens-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/eztexting-com/openapi/eztexting-com-tokens-api-openapi.yml
- filename: eztexting-com-webhooks-api-openapi.yml
  format: yaml
  label: EZ Texting Webhooks API
  slug: eztexting-com-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/eztexting-com/openapi/eztexting-com-webhooks-api-openapi.yml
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
    text: We may offer you certain add-on services (including but not limited to AI Reply and AI Compose) that utilize artificial intelligence technology to generate marketing content
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: https://www.eztexting.com/llms.txt
    x-probed: https://eztexting.com
  train_ai:
    stance: conditional
    text: the AI technology may analyze and learn from your publicly available data, including but not limited to your marketing materials, website content, and social media posts
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: EZ Texting
provenance_date: '2026-11-09'
provider_name: EZ Texting
provider_slug: eztexting-com
slug: eztexting-com-ai-preferences
source_date: '2026-11-09'
source_filename: eztexting-com-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.eztexting.com/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: EZ Texting\naid: eztexting-com\nurl: https://www.eztexting.com/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\n  truncated: true\ntrain_ai:\n  stance: conditional\n  text: the AI technology may analyze and learn from your publicly available data, including but not limited to\n    your marketing materials, website content, and social media posts\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: allowed\n  text: We may offer you certain add-on services (including but not limited to AI Reply and AI Compose) that utilize\n    artificial intelligence technology to generate marketing content\nagent_onboarding:\n\
  \  stance: unstated\n  text: null\nagent_actions:\n  stance: unstated\n  text: null\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://www.eztexting.com/llms.txt\n  x-probed: https://eztexting.com\n"
source_yaml_url: https://artifacts.apis.io/eztexting-com/ai-preferences/eztexting-com-ai-preferences.yml
stated_fields:
- train_ai
- ai_use
summary_line: 2 quoted statements, read from EZ Texting's own page on 2026-11-09.
synthetic: false
tags:
- SMS
- Marketing
- Communications
- Text Messaging
---
