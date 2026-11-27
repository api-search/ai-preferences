---
api_specs:
- filename: videogen-io-account-api-openapi.yml
  format: yaml
  label: VideoGen Account API
  slug: videogen-io-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/videogen-io/openapi/videogen-io-account-api-openapi.yml
- filename: videogen-io-assistant-api-openapi.yml
  format: yaml
  label: VideoGen Assistant API
  slug: videogen-io-assistant-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/videogen-io/openapi/videogen-io-assistant-api-openapi.yml
- filename: videogen-io-entities-api-openapi.yml
  format: yaml
  label: VideoGen Entities API
  slug: videogen-io-entities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/videogen-io/openapi/videogen-io-entities-api-openapi.yml
- filename: videogen-io-files-api-openapi.yml
  format: yaml
  label: VideoGen Files API
  slug: videogen-io-files-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/videogen-io/openapi/videogen-io-files-api-openapi.yml
- filename: videogen-io-projects-api-openapi.yml
  format: yaml
  label: VideoGen Projects API
  slug: videogen-io-projects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/videogen-io/openapi/videogen-io-projects-api-openapi.yml
- filename: videogen-io-resources-api-openapi.yml
  format: yaml
  label: VideoGen Resources API
  slug: videogen-io-resources-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/videogen-io/openapi/videogen-io-resources-api-openapi.yml
- filename: videogen-io-text-api-openapi.yml
  format: yaml
  label: VideoGen Text API
  slug: videogen-io-text-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/videogen-io/openapi/videogen-io-text-api-openapi.yml
- filename: videogen-io-tools-api-openapi.yml
  format: yaml
  label: VideoGen Tools API
  slug: videogen-io-tools-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/videogen-io/openapi/videogen-io-tools-api-openapi.yml
- filename: videogen-io-webhook-events-api-openapi.yml
  format: yaml
  label: VideoGen Webhook events API
  slug: videogen-io-webhook-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/videogen-io/openapi/videogen-io-webhook-events-api-openapi.yml
- filename: videogen-io-webhooks-api-openapi.yml
  format: yaml
  label: VideoGen Webhooks API
  slug: videogen-io-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/videogen-io/openapi/videogen-io-webhooks-api-openapi.yml
- filename: videogen-io-workflows-api-openapi.yml
  format: yaml
  label: VideoGen Workflows API
  slug: videogen-io-workflows-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/videogen-io/openapi/videogen-io-workflows-api-openapi.yml
claim_count: 3
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: you will not access the Site through automated or non-human means, whether through a bot, script or otherwise
  agent_onboarding:
    stance: prohibited
    text: creating user accounts by automated means or under false pretenses.
  agent_purchases:
    stance: prohibited
    text: Use a buying agent or purchasing agent to make purchases on the Site.
  ai_use:
    stance: unstated
    text: null
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: https://videogen.io/llms.txt
    x-probed: https://videogen.io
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
name: VideoGen
provenance_date: '2026-11-10'
provider_name: VideoGen
provider_slug: videogen-io
slug: videogen-io-ai-preferences
source_date: '2026-11-10'
source_filename: videogen-io-ai-preferences.yml
source_heading: AI Preferences
source_page: https://videogen.io/terms-of-service
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: VideoGen\naid: videogen-io\nurl: https://videogen.io/terms-of-service\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: prohibited\n  text: creating user accounts by automated means or under false pretenses.\nagent_actions:\n  stance: prohibited\n  text: you will not access the Site through automated or non-human means, whether through a bot, script or otherwise\nagent_purchases:\n  stance: prohibited\n  text: Use a buying agent or purchasing agent to make purchases\
  \ on the Site.\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://videogen.io/llms.txt\n  x-probed: https://videogen.io\n"
source_yaml_url: https://artifacts.apis.io/videogen-io/ai-preferences/videogen-io-ai-preferences.yml
stated_fields:
- agent_onboarding
- agent_actions
- agent_purchases
summary_line: 3 quoted statements, read from VideoGen's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Artificial Intelligence
- Video
- Automation
- Platform
---
