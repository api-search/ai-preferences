---
api_specs:
- filename: spritecook-ai-account-api-openapi.yml
  format: yaml
  label: spritecook-ai Account API
  slug: spritecook-ai-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spritecook-ai/openapi/spritecook-ai-account-api-openapi.yml
- filename: spritecook-ai-animation-api-openapi.yml
  format: yaml
  label: spritecook-ai Animation API
  slug: spritecook-ai-animation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spritecook-ai/openapi/spritecook-ai-animation-api-openapi.yml
- filename: spritecook-ai-assets-api-openapi.yml
  format: yaml
  label: spritecook-ai Assets API
  slug: spritecook-ai-assets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spritecook-ai/openapi/spritecook-ai-assets-api-openapi.yml
- filename: spritecook-ai-catalog-api-openapi.yml
  format: yaml
  label: spritecook-ai Catalog API
  slug: spritecook-ai-catalog-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spritecook-ai/openapi/spritecook-ai-catalog-api-openapi.yml
- filename: spritecook-ai-generation-api-openapi.yml
  format: yaml
  label: spritecook-ai Generation API
  slug: spritecook-ai-generation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spritecook-ai/openapi/spritecook-ai-generation-api-openapi.yml
- filename: spritecook-ai-jobs-api-openapi.yml
  format: yaml
  label: spritecook-ai Jobs API
  slug: spritecook-ai-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spritecook-ai/openapi/spritecook-ai-jobs-api-openapi.yml
claim_count: 3
description: ''
doc:
  agent_actions:
    stance: conditional
    text: No automated scraping, crawling, or bulk downloading of generated assets beyond normal API usage.
  agent_onboarding:
    stance: conditional
    text: You must not create or use multiple accounts, email aliases, or automated signups to obtain additional free credits, recurring free allocations, signup bonuses, or promotional benefits beyond the applicable limits.
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: allowed
    text: We use third-party model providers behind the scenes, including OpenAI, Google Gemini, and xAI.
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: https://www.spritecook.ai/llms.txt
    x-probed: https://spritecook.ai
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
name: spritecook-ai
provenance_date: '2026-11-10'
provider_name: spritecook-ai
provider_slug: spritecook-ai
slug: spritecook-ai-ai-preferences
source_date: '2026-11-10'
source_filename: spritecook-ai-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.spritecook.ai/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: spritecook-ai\naid: spritecook-ai\nurl: https://www.spritecook.ai/terms\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: allowed\n  text: We use third-party model providers behind the scenes, including OpenAI, Google Gemini, and xAI.\nagent_onboarding:\n  stance: conditional\n  text: You must not create or use multiple accounts, email aliases, or automated signups to obtain additional free\n    credits, recurring free allocations, signup bonuses, or promotional benefits beyond the applicable limits.\nagent_actions:\n\
  \  stance: conditional\n  text: No automated scraping, crawling, or bulk downloading of generated assets beyond normal API usage.\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://www.spritecook.ai/llms.txt\n  x-probed: https://spritecook.ai\n"
source_yaml_url: https://artifacts.apis.io/spritecook-ai/ai-preferences/spritecook-ai-ai-preferences.yml
stated_fields:
- ai_use
- agent_onboarding
- agent_actions
summary_line: 3 quoted statements, read from spritecook-ai's own page on 2026-11-10.
synthetic: false
tags:
- Artificial Intelligence
- Pixel Art
- Game Development
- Software-as-a-Service
- Graphics
---
