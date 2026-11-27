---
api_specs:
- filename: astrology-api-astrocartography-api-openapi.yml
  format: yaml
  label: Astrology API Astrocartography API
  slug: astrology-api-astrocartography-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/astrology-api/openapi/astrology-api-astrocartography-api-openapi.yml
- filename: astrology-api-face-reading-api-openapi.yml
  format: yaml
  label: Astrology API Face Reading API
  slug: astrology-api-face-reading-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/astrology-api/openapi/astrology-api-face-reading-api-openapi.yml
- filename: astrology-api-human-design-api-openapi.yml
  format: yaml
  label: Astrology API Human Design API
  slug: astrology-api-human-design-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/astrology-api/openapi/astrology-api-human-design-api-openapi.yml
- filename: astrology-api-palm-reading-api-openapi.yml
  format: yaml
  label: Astrology API Palm Reading API
  slug: astrology-api-palm-reading-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/astrology-api/openapi/astrology-api-palm-reading-api-openapi.yml
- filename: astrology-api-palmistry-service-api-api-openapi.yml
  format: yaml
  label: Astrology API Palmistry Service API
  slug: astrology-api-palmistry-service-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/astrology-api/openapi/astrology-api-palmistry-service-api-api-openapi.yml
- filename: astrology-api-pdf-reports-api-openapi.yml
  format: yaml
  label: Astrology API PDF Reports API
  slug: astrology-api-pdf-reports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/astrology-api/openapi/astrology-api-pdf-reports-api-openapi.yml
- filename: astrology-api-prediction-api-openapi.yml
  format: yaml
  label: Astrology API Prediction API
  slug: astrology-api-prediction-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/astrology-api/openapi/astrology-api-prediction-api-openapi.yml
- filename: astrology-api-vedic-astrology-api-openapi.yml
  format: yaml
  label: Astrology API Vedic Astrology API
  slug: astrology-api-vedic-astrology-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/astrology-api/openapi/astrology-api-vedic-astrology-api-openapi.yml
- filename: astrology-api-western-astrology-api-openapi.yml
  format: yaml
  label: Astrology API Western Astrology API
  slug: astrology-api-western-astrology-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/astrology-api/openapi/astrology-api-western-astrology-api-openapi.yml
- filename: astrology-api-compatibility-api-openapi.yml
  format: yaml
  label: Astrology API Compatibility API
  slug: astrology-api-compatibility-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/astrology-api/openapi/astrology-api-compatibility-api-openapi.yml
- filename: astrology-api-compatibility-report-api-openapi.yml
  format: yaml
  label: Astrology API Compatibility Report API
  slug: astrology-api-compatibility-report-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/astrology-api/openapi/astrology-api-compatibility-report-api-openapi.yml
- filename: astrology-api-palm-query-api-openapi.yml
  format: yaml
  label: Astrology API Palm Query API
  slug: astrology-api-palm-query-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/astrology-api/openapi/astrology-api-palm-query-api-openapi.yml
- filename: astrology-api-palm-report-api-openapi.yml
  format: yaml
  label: Astrology API Palm Report API
  slug: astrology-api-palm-report-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/astrology-api/openapi/astrology-api-palm-report-api-openapi.yml
- filename: astrology-api-report-status-api-openapi.yml
  format: yaml
  label: Astrology API Report Status API
  slug: astrology-api-report-status-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/astrology-api/openapi/astrology-api-report-status-api-openapi.yml
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: conditional
    text: Abuse or excessively frequent requests to Vedic Rishi via the API may result in the temporary or permanent suspension of your account's access to the API.
  agent_onboarding:
    stance: prohibited
    text: Accounts registered by "bots" or other automated methods are not permitted.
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
    llms_txt_url: https://astrologyapi.com/llms.txt
    x-probed: https://www.astrologyapi.com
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
name: Astrology API
provenance_date: '2026-11-09'
provider_name: Astrology API
provider_slug: astrology-api
slug: astrology-api-ai-preferences
source_date: '2026-11-09'
source_filename: astrology-api-ai-preferences.yml
source_heading: AI Preferences
source_page: https://astrologyapi.com/legal/terms-service
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Astrology API\naid: astrology-api\nurl: https://astrologyapi.com/legal/terms-service\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: prohibited\n  text: Accounts registered by \"bots\" or other automated methods are not permitted.\nagent_actions:\n  stance: conditional\n  text: Abuse or excessively frequent requests to Vedic Rishi via the API may result in the temporary or permanent\n    suspension of your account's access to the API.\nagent_purchases:\n  stance:\
  \ unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://astrologyapi.com/llms.txt\n  x-probed: https://www.astrologyapi.com\n"
source_yaml_url: https://artifacts.apis.io/astrology-api/ai-preferences/astrology-api-ai-preferences.yml
stated_fields:
- agent_onboarding
- agent_actions
summary_line: 2 quoted statements, read from Astrology API's own page on 2026-11-09.
synthetic: false
tags:
- Astrology
- Horoscopes
- Zodiac
- Vedic Astrology
- Western Astrology
- Kundli
- Panchang
- Numerology
- Tarot
- Palmistry
- Human Design
- Astrocartography
- PDF Reports
- MCP
- Ephemeris
---
