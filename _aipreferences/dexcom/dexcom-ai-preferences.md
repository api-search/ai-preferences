---
api_specs:
- filename: dexcom-alerts-api-openapi.yml
  format: yaml
  label: Dexcom Alerts API
  slug: dexcom-alerts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dexcom/openapi/dexcom-alerts-api-openapi.yml
- filename: dexcom-authentication-api-openapi.yml
  format: yaml
  label: Dexcom Authentication API
  slug: dexcom-authentication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dexcom/openapi/dexcom-authentication-api-openapi.yml
- filename: dexcom-calibrations-api-openapi.yml
  format: yaml
  label: Dexcom Calibrations API
  slug: dexcom-calibrations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dexcom/openapi/dexcom-calibrations-api-openapi.yml
- filename: dexcom-data-range-api-openapi.yml
  format: yaml
  label: Dexcom Data Range API
  slug: dexcom-data-range-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dexcom/openapi/dexcom-data-range-api-openapi.yml
- filename: dexcom-devices-api-openapi.yml
  format: yaml
  label: Dexcom Devices API
  slug: dexcom-devices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dexcom/openapi/dexcom-devices-api-openapi.yml
- filename: dexcom-estimated-glucose-values-api-openapi.yml
  format: yaml
  label: Dexcom Estimated Glucose Values API
  slug: dexcom-estimated-glucose-values-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dexcom/openapi/dexcom-estimated-glucose-values-api-openapi.yml
- filename: dexcom-events-api-openapi.yml
  format: yaml
  label: Dexcom Events API
  slug: dexcom-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dexcom/openapi/dexcom-events-api-openapi.yml
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: use any automated process or service (such as a bot, a spider, or periodic caching of information) to access or use any DexCom Service or Software App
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
    x-probed: https://www.dexcom.com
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
name: Dexcom
provenance_date: '2026-11-09'
provider_name: Dexcom
provider_slug: dexcom
slug: dexcom-ai-preferences
source_date: '2026-11-09'
source_filename: dexcom-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.dexcom.com/legal/terms-of-use
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Dexcom\naid: dexcom\nurl: https://www.dexcom.com/legal/terms-of-use\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\n  truncated: true\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: use any automated process or service (such as a bot, a spider, or periodic caching of information) to access\n    or use any DexCom Service or Software App\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n\
  \  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://www.dexcom.com\n"
source_yaml_url: https://artifacts.apis.io/dexcom/ai-preferences/dexcom-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from Dexcom's own page on 2026-11-09.
synthetic: false
tags:
- Continuous Glucose Monitoring
- Diabetes
- Digital Health
- Glucose
- Healthcare
- Medical Devices
- Wearables
---
