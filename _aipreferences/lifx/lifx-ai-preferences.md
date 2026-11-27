---
api_specs:
- filename: lifx-color-api-openapi.yml
  format: yaml
  label: LIFX Color API
  slug: lifx-color-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lifx/openapi/lifx-color-api-openapi.yml
- filename: lifx-lights-api-openapi.yml
  format: yaml
  label: LIFX Lights API
  slug: lifx-lights-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lifx/openapi/lifx-lights-api-openapi.yml
- filename: lifx-scenes-api-openapi.yml
  format: yaml
  label: LIFX Scenes API
  slug: lifx-scenes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lifx/openapi/lifx-scenes-api-openapi.yml
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: scrape, crawl, or otherwise extract data from the Services through automated means without our express written permission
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
    llms_txt_url: https://www.lifx.com/llms.txt
    x-probed: https://lifx.com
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
name: LIFX
provenance_date: '2026-11-09'
provider_name: LIFX
provider_slug: lifx
slug: lifx-ai-preferences
source_date: '2026-11-09'
source_filename: lifx-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.lifx.com/policies/terms-of-service
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: LIFX\naid: lifx\nurl: https://www.lifx.com/policies/terms-of-service\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: scrape, crawl, or otherwise extract data from the Services through automated means without our express written\n    permission\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://www.lifx.com/llms.txt\n\
  \  x-probed: https://lifx.com\n"
source_yaml_url: https://artifacts.apis.io/lifx/ai-preferences/lifx-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from LIFX's own page on 2026-11-09.
synthetic: false
tags:
- Smart Lighting
- Wi‑Fi Bulbs
- Home Automation
- Lighting Fixtures
---
