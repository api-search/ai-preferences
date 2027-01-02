---
api_specs:
- filename: hivemq-asyncapi.yml
  format: yaml
  label: HiveMQ MQTT over WebSocket
  slug: mqtt-websocket
  spec_type: AsyncAPI
  url: https://raw.githubusercontent.com/api-evangelist/hivemq/refs/heads/main/asyncapi/hivemq-asyncapi.yml
- filename: hivemq-data-hub-api-openapi.yml
  format: yaml
  label: HiveMQ Data Hub API
  slug: hivemq-data-hub-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hivemq/openapi/hivemq-data-hub-api-openapi.yml
- filename: hivemq-management-api-openapi.yml
  format: yaml
  label: HiveMQ Management API
  slug: hivemq-management-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hivemq/openapi/hivemq-management-api-openapi.yml
- filename: hivemq-mqtt-api-openapi.yml
  format: yaml
  label: HiveMQ Mqtt API
  slug: hivemq-mqtt-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hivemq/openapi/hivemq-mqtt-api-openapi.yml
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: You may not copy, sell, scrape, reverse-engineer, or misuse the Sites or their content.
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
    llms_txt_url: https://www.hivemq.com/llms.txt
    x-probed: https://www.hivemq.com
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
name: HiveMQ
provenance_date: '2026-11-09'
provider_name: HiveMQ
provider_slug: hivemq
slug: hivemq-ai-preferences
source_date: '2026-11-09'
source_filename: hivemq-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.hivemq.com/legal/terms-of-service/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: HiveMQ\naid: hivemq\nurl: https://www.hivemq.com/legal/terms-of-service/\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: You may not copy, sell, scrape, reverse-engineer, or misuse the Sites or their content.\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://www.hivemq.com/llms.txt\n  x-probed:\
  \ https://www.hivemq.com\n"
source_yaml_url: https://artifacts.apis.io/hivemq/ai-preferences/hivemq-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from HiveMQ's own page on 2026-11-09.
synthetic: false
tags:
- MQTT
- IoT
- Messaging
- Message Broker
- Pub/Sub
- WebSocket
- Real-Time
---
