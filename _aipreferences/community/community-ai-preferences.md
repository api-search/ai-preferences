---
api_specs:
- filename: community-member-data-api-openapi.yml
  format: yaml
  label: Community Member Data API
  slug: community-member-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/community/openapi/community-member-data-api-openapi.yml
- filename: community-messaging-api-openapi.yml
  format: yaml
  label: Community Messaging API
  slug: community-messaging-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/community/openapi/community-messaging-api-openapi.yml
- filename: community-tags-api-openapi.yml
  format: yaml
  label: Community Tags API
  slug: community-tags-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/community/openapi/community-tags-api-openapi.yml
claim_count: 4
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: (v) use unauthorized or automated means to create accounts or send messages
  agent_onboarding:
    stance: prohibited
    text: (v) use unauthorized or automated means to create accounts or send messages
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: allowed
    text: Community may use AI to transcribe and analyze your communications to us, and use AI-generated responses to your communications with Community
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: null
    x-probed: https://community.com
  train_ai:
    stance: allowed
    text: Your User Data may be used to train and enhance our proprietary AI models to improve the functionality, accuracy, and security of our services.
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Community
provenance_date: '2026-11-09'
provider_name: Community
provider_slug: community
slug: community-ai-preferences
source_date: '2026-11-09'
source_filename: community-ai-preferences.yml
source_heading: AI Preferences
source_page: https://community.com/legal/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Community\naid: community\nurl: https://community.com/legal/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: allowed\n  text: Your User Data may be used to train and enhance our proprietary AI models to improve the functionality,\n    accuracy, and security of our services.\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: allowed\n  text: Community may use AI to transcribe and analyze your communications to us, and use AI-generated responses\n    to your communications with Community\nagent_onboarding:\n  stance: prohibited\n  text: (v) use unauthorized or automated means to create\
  \ accounts or send messages\nagent_actions:\n  stance: prohibited\n  text: (v) use unauthorized or automated means to create accounts or send messages\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://community.com\n"
source_yaml_url: https://artifacts.apis.io/community/ai-preferences/community-ai-preferences.yml
stated_fields:
- train_ai
- ai_use
- agent_onboarding
- agent_actions
summary_line: 4 quoted statements, read from Community's own page on 2026-11-09.
synthetic: false
tags:
- Messaging
- SMS
- Communications
- Marketing
- Creators
- Webhook
- Company
---
