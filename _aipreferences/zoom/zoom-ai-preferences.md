---
api_specs:
- filename: zoom-meeting--openapi-original.yml
  format: yaml
  label: Zoom Meeting API
  slug: zoom-meeting-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zoom/openapi/_original/zoom-meeting--openapi-original.yml
- filename: zoom-account-api-openapi.yml
  format: yaml
  label: Zoom Account API
  slug: zoom-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zoom/openapi/zoom-account-api-openapi.yml
- filename: zoom-chat-api-openapi.yml
  format: yaml
  label: Zoom Chat API
  slug: zoom-chat-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zoom/openapi/zoom-chat-api-openapi.yml
- filename: zoom-cloud-recording-api-openapi.yml
  format: yaml
  label: Zoom Cloud Recording API
  slug: zoom-cloud-recording-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zoom/openapi/zoom-cloud-recording-api-openapi.yml
- filename: zoom-dashboard-api-openapi.yml
  format: yaml
  label: Zoom Dashboard API
  slug: zoom-dashboard-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zoom/openapi/zoom-dashboard-api-openapi.yml
- filename: zoom-device-api-openapi.yml
  format: yaml
  label: Zoom Device API
  slug: zoom-device-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zoom/openapi/zoom-device-api-openapi.yml
- filename: zoom-group-api-openapi.yml
  format: yaml
  label: Zoom Group API
  slug: zoom-group-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zoom/openapi/zoom-group-api-openapi.yml
- filename: zoom-im-group-api-openapi.yml
  format: yaml
  label: Zoom IM Group API
  slug: zoom-im-group-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zoom/openapi/zoom-im-group-api-openapi.yml
- filename: zoom-meeting-live-stream-api-openapi.yml
  format: yaml
  label: Zoom Meeting Live Stream API
  slug: zoom-meeting-live-stream-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zoom/openapi/zoom-meeting-live-stream-api-openapi.yml
- filename: zoom-meeting-participants-api-openapi.yml
  format: yaml
  label: Zoom Meeting Participants API
  slug: zoom-meeting-participants-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zoom/openapi/zoom-meeting-participants-api-openapi.yml
- filename: zoom-meeting-polls-api-openapi.yml
  format: yaml
  label: Zoom Meeting Polls API
  slug: zoom-meeting-polls-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zoom/openapi/zoom-meeting-polls-api-openapi.yml
- filename: zoom-meeting-recordings-api-openapi.yml
  format: yaml
  label: Zoom Meeting Recordings API
  slug: zoom-meeting-recordings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zoom/openapi/zoom-meeting-recordings-api-openapi.yml
- filename: zoom-meeting-registrants-api-openapi.yml
  format: yaml
  label: Zoom Meeting Registrants API
  slug: zoom-meeting-registrants-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zoom/openapi/zoom-meeting-registrants-api-openapi.yml
- filename: zoom-meetings-api-openapi.yml
  format: yaml
  label: Zoom Meetings API
  slug: zoom-meetings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zoom/openapi/zoom-meetings-api-openapi.yml
- filename: zoom-report-api-openapi.yml
  format: yaml
  label: Zoom Report API
  slug: zoom-report-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zoom/openapi/zoom-report-api-openapi.yml
- filename: zoom-user-api-openapi.yml
  format: yaml
  label: Zoom User API
  slug: zoom-user-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zoom/openapi/zoom-user-api-openapi.yml
- filename: zoom-webinar-api-openapi.yml
  format: yaml
  label: Zoom Webinar API
  slug: zoom-webinar-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zoom/openapi/zoom-webinar-api-openapi.yml
claim_count: 1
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
    stance: unstated
    text: null
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: null
    x-probed: https://zoom.us
  train_ai:
    stance: prohibited
    text: Zoom does not use any of your audio, video, chat, screen sharing, attachments or other communications-like Customer Content (such as poll results, whiteboard and reactions) to train Zoom or third-party artificial intelligence models.
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Zoom
provenance_date: '2026-11-10'
provider_name: Zoom
provider_slug: zoom
slug: zoom-ai-preferences
source_date: '2026-11-10'
source_filename: zoom-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.zoom.com/en/trust/terms/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Zoom\naid: zoom\nurl: https://www.zoom.com/en/trust/terms/\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\n  truncated: true\ntrain_ai:\n  stance: prohibited\n  text: Zoom does not use any of your audio, video, chat, screen sharing, attachments or other communications-like\n    Customer Content (such as poll results, whiteboard and reactions) to train Zoom or third-party artificial intelligence\n    models.\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: unstated\n  text: null\nagent_purchases:\n  stance:\
  \ unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://zoom.us\n"
source_yaml_url: https://artifacts.apis.io/zoom/ai-preferences/zoom-ai-preferences.yml
stated_fields:
- train_ai
summary_line: 1 quoted statement, read from Zoom's own page on 2026-11-10.
synthetic: false
tags:
- Video
- Zoom
- Chat
- Collaboration
- Communications
- Meetings
- Video Conferencing
- Webinars
---
