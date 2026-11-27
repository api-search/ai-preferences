---
api_specs:
- filename: discord-interactions-api-openapi.yml
  format: yaml
  label: Discord Interactions API
  slug: discord-interactions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/discord/openapi/discord-interactions-api-openapi.yml
- filename: discord-webhook-events-api-openapi.yml
  format: yaml
  label: Discord Webhook Events API
  slug: discord-webhook-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/discord/openapi/discord-webhook-events-api-openapi.yml
- filename: discord-applications-api-openapi.yml
  format: yaml
  label: Discord Applications API
  slug: discord-applications-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/discord/openapi/discord-applications-api-openapi.yml
- filename: discord-channels-api-openapi.yml
  format: yaml
  label: Discord Channels API
  slug: discord-channels-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/discord/openapi/discord-channels-api-openapi.yml
- filename: discord-gateway-api-openapi.yml
  format: yaml
  label: Discord Gateway API
  slug: discord-gateway-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/discord/openapi/discord-gateway-api-openapi.yml
- filename: discord-guilds-api-openapi.yml
  format: yaml
  label: Discord Guilds API
  slug: discord-guilds-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/discord/openapi/discord-guilds-api-openapi.yml
- filename: discord-invites-api-openapi.yml
  format: yaml
  label: Discord Invites API
  slug: discord-invites-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/discord/openapi/discord-invites-api-openapi.yml
- filename: discord-stage-instances-api-openapi.yml
  format: yaml
  label: Discord Stage Instances API
  slug: discord-stage-instances-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/discord/openapi/discord-stage-instances-api-openapi.yml
- filename: discord-sticker-packs-api-openapi.yml
  format: yaml
  label: Discord Sticker Packs API
  slug: discord-sticker-packs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/discord/openapi/discord-sticker-packs-api-openapi.yml
- filename: discord-stickers-api-openapi.yml
  format: yaml
  label: Discord Stickers API
  slug: discord-stickers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/discord/openapi/discord-stickers-api-openapi.yml
- filename: discord-users-api-openapi.yml
  format: yaml
  label: Discord Users API
  slug: discord-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/discord/openapi/discord-users-api-openapi.yml
- filename: discord-voice-api-openapi.yml
  format: yaml
  label: Discord Voice API
  slug: discord-voice-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/discord/openapi/discord-voice-api-openapi.yml
- filename: discord-webhooks-api-openapi.yml
  format: yaml
  label: Discord Webhooks API
  slug: discord-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/discord/openapi/discord-webhooks-api-openapi.yml
- filename: discord-oauth2-api-openapi.yml
  format: yaml
  label: Discord Oauth2 API
  slug: discord-oauth2-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/discord/openapi/discord-oauth2-api-openapi.yml
- filename: discord-lobbies-api-openapi.yml
  format: yaml
  label: Discord Lobbies API
  slug: discord-lobbies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/discord/openapi/discord-lobbies-api-openapi.yml
- filename: discord-partner-sdk-api-openapi.yml
  format: yaml
  label: Discord Partner Sdk API
  slug: discord-partner-sdk-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/discord/openapi/discord-partner-sdk-api-openapi.yml
- filename: discord-skus-api-openapi.yml
  format: yaml
  label: Discord Skus API
  slug: discord-skus-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/discord/openapi/discord-skus-api-openapi.yml
- filename: discord-soundboard-default-sounds-api-openapi.yml
  format: yaml
  label: Discord Soundboard Default Sounds API
  slug: discord-soundboard-default-sounds-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/discord/openapi/discord-soundboard-default-sounds-api-openapi.yml
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: scraping our services without our written consent, including by using any robot, spider, crawler, scraper, or other automatic device, process, or software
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
    x-probed: https://www.discord.com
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
name: Discord
provenance_date: '2026-11-09'
provider_name: Discord
provider_slug: discord
slug: discord-ai-preferences
source_date: '2026-11-09'
source_filename: discord-ai-preferences.yml
source_heading: AI Preferences
source_page: https://discord.com/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Discord\naid: discord\nurl: https://discord.com/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\n  truncated: true\n  sources:\n  - https://discord.com/terms\n  - https://support-dev.discord.com/hc/en-us/articles/8562894815383-Discord-Developer-Terms-of-Service\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: scraping our services without our written consent, including by using any robot, spider, crawler, scraper,\n    or other automatic\
  \ device, process, or software\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://www.discord.com\n"
source_yaml_url: https://artifacts.apis.io/discord/ai-preferences/discord-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from Discord's own page on 2026-11-09.
synthetic: false
tags:
- Discord
- Chat
- Communications
- Gaming
- Messaging
- Social
- Video
- Voice
- Real-Time
---
