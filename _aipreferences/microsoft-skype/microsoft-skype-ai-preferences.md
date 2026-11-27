---
api_specs:
- filename: microsoft-skype-deliveryreports-api-openapi.yml
  format: yaml
  label: Microsoft Skype Delivery Reports API
  slug: microsoft-skype-deliveryreports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/microsoft-skype/openapi/microsoft-skype-deliveryreports-api-openapi.yml
- filename: microsoft-skype-messages-api-openapi.yml
  format: yaml
  label: Microsoft Skype Messages API
  slug: microsoft-skype-messages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/microsoft-skype/openapi/microsoft-skype-messages-api-openapi.yml
- filename: microsoft-skype-optoutsadd-api-openapi.yml
  format: yaml
  label: Microsoft Skype Opt Outs Add API
  slug: microsoft-skype-optoutsadd-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/microsoft-skype/openapi/microsoft-skype-optoutsadd-api-openapi.yml
- filename: microsoft-skype-optoutscheck-api-openapi.yml
  format: yaml
  label: Microsoft Skype Opt Outs Check API
  slug: microsoft-skype-optoutscheck-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/microsoft-skype/openapi/microsoft-skype-optoutscheck-api-openapi.yml
- filename: microsoft-skype-optoutsremove-api-openapi.yml
  format: yaml
  label: Microsoft Skype Opt Outs Remove API
  slug: microsoft-skype-optoutsremove-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/microsoft-skype/openapi/microsoft-skype-optoutsremove-api-openapi.yml
- filename: microsoft-skype-participants-api-openapi.yml
  format: yaml
  label: Microsoft Skype Participants API
  slug: microsoft-skype-participants-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/microsoft-skype/openapi/microsoft-skype-participants-api-openapi.yml
- filename: microsoft-skype-sms-api-openapi.yml
  format: yaml
  label: Microsoft Skype Sms API
  slug: microsoft-skype-sms-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/microsoft-skype/openapi/microsoft-skype-sms-api-openapi.yml
- filename: microsoft-skype-threads-api-openapi.yml
  format: yaml
  label: Microsoft Skype Threads API
  slug: microsoft-skype-threads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/microsoft-skype/openapi/microsoft-skype-threads-api-openapi.yml
- filename: microsoft-skype-typingnotifications-api-openapi.yml
  format: yaml
  label: Microsoft Skype Typing Notifications API
  slug: microsoft-skype-typingnotifications-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/microsoft-skype/openapi/microsoft-skype-typingnotifications-api-openapi.yml
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: You may not use web scraping, web harvesting, or web data extraction methods to extract data from the AI services.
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
    aipref_header: null
    content_signals: null
    llms_txt_url: null
    x-probed: https://www.skype.com
  train_ai:
    stance: prohibited
    text: You may not use the AI services, or data from the AI services, to create, train, or improve (directly or indirectly) any other AI service.
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Microsoft Skype
provenance_date: '2026-11-10'
provider_name: Microsoft Skype
provider_slug: microsoft-skype
slug: microsoft-skype-ai-preferences
source_date: '2026-11-10'
source_filename: microsoft-skype-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.microsoft.com/en-us/legal/terms-of-use
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Microsoft Skype\naid: microsoft-skype\nurl: https://www.microsoft.com/en-us/legal/terms-of-use\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: You may not use the AI services, or data from the AI services, to create, train, or improve (directly or\n    indirectly) any other AI service.\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: You may not use web scraping, web harvesting, or web data extraction methods to extract data from the AI\n    services.\n\
  agent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: null\n  content_signals: null\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://www.skype.com\n"
source_yaml_url: https://artifacts.apis.io/microsoft-skype/ai-preferences/microsoft-skype-ai-preferences.yml
stated_fields:
- train_ai
- agent_actions
summary_line: 2 quoted statements, read from Microsoft Skype's own page on 2026-11-10.
synthetic: false
tags:
- Communications
- Messaging
- Microsoft
- Video
- Voice
---
