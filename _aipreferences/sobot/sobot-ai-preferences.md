---
api_specs:
- filename: sobot-agent-api-openapi.yml
  format: yaml
  label: Sobot Agent API
  slug: sobot-agent-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sobot/openapi/sobot-agent-api-openapi.yml
- filename: sobot-basic-public-service-api-openapi.yml
  format: yaml
  label: Sobot basic-public/service/坐席信息管理 API
  slug: sobot-basic-public-service-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sobot/openapi/sobot-basic-public-service-api-openapi.yml
- filename: sobot-exts-api-openapi.yml
  format: yaml
  label: Sobot Exts API
  slug: sobot-exts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sobot/openapi/sobot-exts-api-openapi.yml
- filename: sobot-user-api-openapi.yml
  format: yaml
  label: Sobot User API
  slug: sobot-user-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sobot/openapi/sobot-user-api-openapi.yml
- filename: sobot-openapi-plant-store-api-openapi.yml
  format: yaml
  label: Sobot OpenAPI Plant Store API
  slug: sobot-openapi-plant-store-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sobot/openapi/sobot-openapi-plant-store-api-openapi.yml
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: Use manual or automated software, devices, or other processes to "crawl" or "spider" any page of the site; Harvest or scrape any content from the platform or services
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
    llms_txt_url: https://www.sobot.io/llms.txt
    x-probed: https://www.sobot.io
  train_ai:
    stance: unstated
    text: null
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Sobot
provenance_date: '2026-11-10'
provider_name: Sobot
provider_slug: sobot
slug: sobot-ai-preferences
source_date: '2026-11-10'
source_filename: sobot-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.sobot.io/terms-of-services/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Sobot\naid: sobot\nurl: https://www.sobot.io/terms-of-services/\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: Use manual or automated software, devices, or other processes to \"crawl\" or \"spider\" any page of the site;\n    Harvest or scrape any content from the platform or services\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n\
  \  ai_txt_url: null\n  llms_txt_url: https://www.sobot.io/llms.txt\n  x-probed: https://www.sobot.io\n"
source_yaml_url: https://artifacts.apis.io/sobot/ai-preferences/sobot-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from Sobot's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Enterprise
- Contact Center
- Customer Service
- Live Chat
- Chatbots
- Voice
- Ticketing
- WhatsApp
- Omnichannel
- Communications
- Artificial Intelligence
---
