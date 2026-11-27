---
api_specs:
- filename: whoop-activity-id-mapping-api-openapi.yml
  format: yaml
  label: WHOOP Activity ID Mapping API
  slug: whoop-activity-id-mapping-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/whoop/openapi/whoop-activity-id-mapping-api-openapi.yml
- filename: whoop-cycle-api-openapi.yml
  format: yaml
  label: WHOOP Cycle API
  slug: whoop-cycle-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/whoop/openapi/whoop-cycle-api-openapi.yml
- filename: whoop-partner-api-openapi.yml
  format: yaml
  label: WHOOP Partner API
  slug: whoop-partner-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/whoop/openapi/whoop-partner-api-openapi.yml
- filename: whoop-recovery-api-openapi.yml
  format: yaml
  label: WHOOP Recovery API
  slug: whoop-recovery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/whoop/openapi/whoop-recovery-api-openapi.yml
- filename: whoop-sleep-api-openapi.yml
  format: yaml
  label: WHOOP Sleep API
  slug: whoop-sleep-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/whoop/openapi/whoop-sleep-api-openapi.yml
- filename: whoop-user-api-openapi.yml
  format: yaml
  label: WHOOP User API
  slug: whoop-user-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/whoop/openapi/whoop-user-api-openapi.yml
- filename: whoop-workout-api-openapi.yml
  format: yaml
  label: WHOOP Workout API
  slug: whoop-workout-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/whoop/openapi/whoop-workout-api-openapi.yml
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: use of web scraping, web harvesting, or web data extraction methods from WHOOP Services even if the Account owner gives permission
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
    aipref_header: null
    content_signals: null
    llms_txt_url: null
    x-probed: https://www.whoop.com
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
name: WHOOP
provenance_date: '2026-11-10'
provider_name: WHOOP
provider_slug: whoop
slug: whoop-ai-preferences
source_date: '2026-11-10'
source_filename: whoop-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.whoop.com/us/en/whoop-terms-of-use/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: WHOOP\naid: whoop\nurl: https://www.whoop.com/us/en/whoop-terms-of-use/\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\n  truncated: true\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: use of web scraping, web harvesting, or web data extraction methods from WHOOP Services even if the Account\n    owner gives permission\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: null\n  content_signals: null\n  ai_txt_url:\
  \ null\n  llms_txt_url: null\n  x-probed: https://www.whoop.com\n"
source_yaml_url: https://artifacts.apis.io/whoop/ai-preferences/whoop-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from WHOOP's own page on 2026-11-10.
synthetic: false
tags:
- Fitness
- Wearables
- Health
- Recovery
- Sleep
- Workouts
- Strain
- Heart Rate
- Performance
- Wellness
---
