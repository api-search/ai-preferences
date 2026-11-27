---
api_specs:
- filename: seedance2ai-downloads-api-openapi.yml
  format: yaml
  label: Seedance2AI (SixBryan LLC) Downloads API
  slug: seedance2ai-downloads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/seedance2ai/openapi/seedance2ai-downloads-api-openapi.yml
- filename: seedance2ai-image-api-openapi.yml
  format: yaml
  label: Seedance2AI (SixBryan LLC) Image API
  slug: seedance2ai-image-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/seedance2ai/openapi/seedance2ai-image-api-openapi.yml
- filename: seedance2ai-tasks-api-openapi.yml
  format: yaml
  label: Seedance2AI (SixBryan LLC) Tasks API
  slug: seedance2ai-tasks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/seedance2ai/openapi/seedance2ai-tasks-api-openapi.yml
- filename: seedance2ai-video-api-openapi.yml
  format: yaml
  label: Seedance2AI (SixBryan LLC) Video API
  slug: seedance2ai-video-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/seedance2ai/openapi/seedance2ai-video-api-openapi.yml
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
    llms_txt_url: https://www.seedance2ai.io/llms.txt
    x-probed: https://www.seedance2ai.io
  train_ai:
    stance: prohibited
    text: We do not use your uploaded images, videos, or generated content to train our AI models.
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Seedance2AI (SixBryan LLC)
provenance_date: '2026-11-10'
provider_name: Seedance2AI (SixBryan LLC)
provider_slug: seedance2ai
slug: seedance2ai-ai-preferences
source_date: '2026-11-10'
source_filename: seedance2ai-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.seedance2ai.io/terms-of-use
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Seedance2AI (SixBryan LLC)\naid: seedance2ai\nurl: https://www.seedance2ai.io/terms-of-use\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: We do not use your uploaded images, videos, or generated content to train our AI models.\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: unstated\n  text: null\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://www.seedance2ai.io/llms.txt\n\
  \  x-probed: https://www.seedance2ai.io\n"
source_yaml_url: https://artifacts.apis.io/seedance2ai/ai-preferences/seedance2ai-ai-preferences.yml
stated_fields:
- train_ai
summary_line: 1 quoted statement, read from Seedance2AI (SixBryan LLC)'s own page on 2026-11-10.
synthetic: false
tags:
- Company
- Artificial Intelligence
- Video Generation
- Multi-Modal
- Developer Platform
---
