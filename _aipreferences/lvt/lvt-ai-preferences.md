---
api_specs:
- filename: lvt-cameras-api-openapi.yml
  format: yaml
  label: LVT Cameras API
  slug: lvt-cameras-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lvt/openapi/lvt-cameras-api-openapi.yml
- filename: lvt-events-api-openapi.yml
  format: yaml
  label: LVT Events API
  slug: lvt-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lvt/openapi/lvt-events-api-openapi.yml
- filename: lvt-liveunits-api-openapi.yml
  format: yaml
  label: LVT Live Units API
  slug: lvt-liveunits-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lvt/openapi/lvt-liveunits-api-openapi.yml
- filename: lvt-locations-api-openapi.yml
  format: yaml
  label: LVT Locations API
  slug: lvt-locations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lvt/openapi/lvt-locations-api-openapi.yml
- filename: lvt-media-api-openapi.yml
  format: yaml
  label: LVT Media API
  slug: lvt-media-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lvt/openapi/lvt-media-api-openapi.yml
- filename: lvt-streams-api-openapi.yml
  format: yaml
  label: LVT Streams API
  slug: lvt-streams-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lvt/openapi/lvt-streams-api-openapi.yml
- filename: lvt-talkdown-api-openapi.yml
  format: yaml
  label: LVT Talkdown API
  slug: lvt-talkdown-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lvt/openapi/lvt-talkdown-api-openapi.yml
- filename: lvt-webhooks-api-openapi.yml
  format: yaml
  label: LVT Webhooks API
  slug: lvt-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lvt/openapi/lvt-webhooks-api-openapi.yml
- filename: lvt-public-keys-api-openapi.yml
  format: yaml
  label: LVT Public Keys API
  slug: lvt-public-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lvt/openapi/lvt-public-keys-api-openapi.yml
claim_count: 3
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: automatically or programmatically extract any data of the System, including any Results (defined below)
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: conditional
    text: The use of AI Technology is subject to the AI Acceptable Use Policy.
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: https://www.lvt.com/llms.txt
    x-probed: https://www.lvt.com
  train_ai:
    stance: allowed
    text: including through the training of AI Technology
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: LVT
provenance_date: '2026-11-10'
provider_name: LVT
provider_slug: lvt
slug: lvt-ai-preferences
source_date: '2026-11-10'
source_filename: lvt-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.lvt.com/legal/msa
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: LVT\naid: lvt\nurl: https://www.lvt.com/legal/msa\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\n  truncated: true\ntrain_ai:\n  stance: allowed\n  text: including through the training of AI Technology\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: conditional\n  text: The use of AI Technology is subject to the AI Acceptable Use Policy.\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: automatically or programmatically extract any data of the System, including any Results (defined below)\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header:\
  \ false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://www.lvt.com/llms.txt\n  x-probed: https://www.lvt.com\n"
source_yaml_url: https://artifacts.apis.io/lvt/ai-preferences/lvt-ai-preferences.yml
stated_fields:
- train_ai
- ai_use
- agent_actions
summary_line: 3 quoted statements, read from LVT's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Physical Security
- Video Surveillance
- Camera
- Video Streaming
- WebRTC
- RTSP
- ONVIF
- IoT
- Alerts
- Webhook
- Public Safety
- Retail
- Critical Infrastructure
---
