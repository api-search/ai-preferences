---
api_specs:
- filename: talkpix-estimate-api-openapi.yml
  format: yaml
  label: TalkPix API Estimate API
  slug: talkpix-estimate-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/talkpix/openapi/talkpix-estimate-api-openapi.yml
- filename: talkpix-me-api-openapi.yml
  format: yaml
  label: TalkPix API Me API
  slug: talkpix-me-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/talkpix/openapi/talkpix-me-api-openapi.yml
- filename: talkpix-talkpix-api-api-api-openapi.yml
  format: yaml
  label: TalkPix API TalkPix API API
  slug: talkpix-talkpix-api-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/talkpix/openapi/talkpix-talkpix-api-api-api-openapi.yml
- filename: talkpix-uploads-api-openapi.yml
  format: yaml
  label: TalkPix API Uploads API
  slug: talkpix-uploads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/talkpix/openapi/talkpix-uploads-api-openapi.yml
- filename: talkpix-videos-api-openapi.yml
  format: yaml
  label: TalkPix API Videos API
  slug: talkpix-videos-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/talkpix/openapi/talkpix-videos-api-openapi.yml
- filename: talkpix-voices-api-openapi.yml
  format: yaml
  label: TalkPix API Voices API
  slug: talkpix-voices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/talkpix/openapi/talkpix-voices-api-openapi.yml
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: conditional
    text: We may rate-limit, suspend, or revoke keys that are used abusively or in breach of these Terms.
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
    content_signals: true
    llms_txt_url: https://www.talkpix.ai/llms.txt
    x-probed: https://www.talkpix.ai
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
name: TalkPix API
provenance_date: '2026-11-10'
provider_name: TalkPix API
provider_slug: talkpix
slug: talkpix-ai-preferences
source_date: '2026-11-10'
source_filename: talkpix-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.talkpix.ai/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: TalkPix API\naid: talkpix\nurl: https://www.talkpix.ai/terms\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: conditional\n  text: We may rate-limit, suspend, or revoke keys that are used abusively or in breach of these Terms.\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: true\n  ai_txt_url: null\n  llms_txt_url: https://www.talkpix.ai/llms.txt\n  x-probed:\
  \ https://www.talkpix.ai\n"
source_yaml_url: https://artifacts.apis.io/talkpix/ai-preferences/talkpix-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from TalkPix API's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Artificial Intelligence
- Video
- Talking Photo
- Media
---
