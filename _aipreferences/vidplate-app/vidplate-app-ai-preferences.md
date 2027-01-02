---
api_specs:
- filename: vidplate-app-account-api-openapi.yml
  format: yaml
  label: VidPlate Account API
  slug: vidplate-app-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vidplate-app/openapi/vidplate-app-account-api-openapi.yml
- filename: vidplate-app-render-nodes-api-openapi.yml
  format: yaml
  label: VidPlate Render nodes API
  slug: vidplate-app-render-nodes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vidplate-app/openapi/vidplate-app-render-nodes-api-openapi.yml
- filename: vidplate-app-render-presets-api-openapi.yml
  format: yaml
  label: VidPlate Render presets API
  slug: vidplate-app-render-presets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vidplate-app/openapi/vidplate-app-render-presets-api-openapi.yml
- filename: vidplate-app-renders-api-openapi.yml
  format: yaml
  label: VidPlate Renders API
  slug: vidplate-app-renders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vidplate-app/openapi/vidplate-app-renders-api-openapi.yml
- filename: vidplate-app-storage-destinations-api-openapi.yml
  format: yaml
  label: VidPlate Storage destinations API
  slug: vidplate-app-storage-destinations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vidplate-app/openapi/vidplate-app-storage-destinations-api-openapi.yml
- filename: vidplate-app-templates-api-openapi.yml
  format: yaml
  label: VidPlate Templates API
  slug: vidplate-app-templates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vidplate-app/openapi/vidplate-app-templates-api-openapi.yml
- filename: vidplate-app-uploads-api-openapi.yml
  format: yaml
  label: VidPlate Uploads API
  slug: vidplate-app-uploads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vidplate-app/openapi/vidplate-app-uploads-api-openapi.yml
- filename: vidplate-app-webhook-endpoints-api-openapi.yml
  format: yaml
  label: VidPlate Webhook endpoints API
  slug: vidplate-app-webhook-endpoints-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vidplate-app/openapi/vidplate-app-webhook-endpoints-api-openapi.yml
- filename: vidplate-app-media-jobs-api-openapi.yml
  format: yaml
  label: VidPlate Media jobs API
  slug: vidplate-app-media-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vidplate-app/openapi/vidplate-app-media-jobs-api-openapi.yml
- filename: vidplate-app-print-api-openapi.yml
  format: yaml
  label: VidPlate Print API
  slug: vidplate-app-print-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vidplate-app/openapi/vidplate-app-print-api-openapi.yml
claim_count: 3
description: ''
doc:
  agent_actions:
    stance: conditional
    text: Users must not use automated scripts, bots, scraping tools, bulk-generation systems, or other methods intended to circumvent usage limits, credit requirements, or Platform restrictions without VidPlate's prior written consent.
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: allowed
    text: Users acknowledge and agree that content, prompts, instructions, images, videos, metadata, and other information submitted through the Platform may be processed by such third-party AI providers solely for the purpose of delivering the requested services and improving Platform functionality.
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: https://vidplate.app/llms.txt
    x-probed: https://vidplate.app
  train_ai:
    stance: conditional
    text: VidPlate will not use identifiable User Content for AI training or model fine-tuning without an express written agreement.
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: VidPlate
provenance_date: '2026-11-10'
provider_name: VidPlate
provider_slug: vidplate-app
slug: vidplate-app-ai-preferences
source_date: '2026-11-10'
source_filename: vidplate-app-ai-preferences.yml
source_heading: AI Preferences
source_page: https://vidplate.app/terms-of-use
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: VidPlate\naid: vidplate-app\nurl: https://vidplate.app/terms-of-use\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\n  truncated: true\ntrain_ai:\n  stance: conditional\n  text: VidPlate will not use identifiable User Content for AI training or model fine-tuning without an express\n    written agreement.\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: allowed\n  text: Users acknowledge and agree that content, prompts, instructions, images, videos, metadata, and other information\n    submitted through the Platform may be processed by such third-party AI providers solely for the purpose of delivering\n    the\
  \ requested services and improving Platform functionality.\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: conditional\n  text: Users must not use automated scripts, bots, scraping tools, bulk-generation systems, or other methods intended\n    to circumvent usage limits, credit requirements, or Platform restrictions without VidPlate's prior written consent.\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://vidplate.app/llms.txt\n  x-probed: https://vidplate.app\n"
source_yaml_url: https://artifacts.apis.io/vidplate-app/ai-preferences/vidplate-app-ai-preferences.yml
stated_fields:
- train_ai
- ai_use
- agent_actions
summary_line: 3 quoted statements, read from VidPlate's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Video
- Rendering
- 3D
- Templates
---
