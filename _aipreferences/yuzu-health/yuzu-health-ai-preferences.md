---
api_specs:
- filename: yuzu-health-accumulator-experimental-api-openapi.yml
  format: yaml
  label: Yuzu Health Accumulator (Experimental) API
  slug: yuzu-health-accumulator-experimental-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/yuzu-health/openapi/yuzu-health-accumulator-experimental-api-openapi.yml
- filename: yuzu-health-benefits-api-openapi.yml
  format: yaml
  label: Yuzu Health Benefits API
  slug: yuzu-health-benefits-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/yuzu-health/openapi/yuzu-health-benefits-api-openapi.yml
- filename: yuzu-health-coverage-api-openapi.yml
  format: yaml
  label: Yuzu Health Coverage API
  slug: yuzu-health-coverage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/yuzu-health/openapi/yuzu-health-coverage-api-openapi.yml
- filename: yuzu-health-enrollment-api-openapi.yml
  format: yaml
  label: Yuzu Health Enrollment API
  slug: yuzu-health-enrollment-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/yuzu-health/openapi/yuzu-health-enrollment-api-openapi.yml
- filename: yuzu-health-eob-experimental-api-openapi.yml
  format: yaml
  label: Yuzu Health EOB (Experimental) API
  slug: yuzu-health-eob-experimental-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/yuzu-health/openapi/yuzu-health-eob-experimental-api-openapi.yml
- filename: yuzu-health-group-policy-api-openapi.yml
  format: yaml
  label: Yuzu Health Group Policy API
  slug: yuzu-health-group-policy-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/yuzu-health/openapi/yuzu-health-group-policy-api-openapi.yml
- filename: yuzu-health-member-api-openapi.yml
  format: yaml
  label: Yuzu Health Member API
  slug: yuzu-health-member-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/yuzu-health/openapi/yuzu-health-member-api-openapi.yml
- filename: yuzu-health-publicapiv1-api-openapi.yml
  format: yaml
  label: Yuzu Health PublicApiV1 API
  slug: yuzu-health-publicapiv1-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/yuzu-health/openapi/yuzu-health-publicapiv1-api-openapi.yml
- filename: yuzu-health-publicapiv2-api-openapi.yml
  format: yaml
  label: Yuzu Health PublicApiV2 API
  slug: yuzu-health-publicapiv2-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/yuzu-health/openapi/yuzu-health-publicapiv2-api-openapi.yml
- filename: yuzu-health-sponsor-api-openapi.yml
  format: yaml
  label: Yuzu Health Sponsor API
  slug: yuzu-health-sponsor-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/yuzu-health/openapi/yuzu-health-sponsor-api-openapi.yml
claim_count: 3
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: use any robot, spider, scraper, or other automated means to access, extract, or compile data from the Platform, systematically retrieve Platform content, or create or compile any collection, compilation, database, or directory, without Yuzu Health's prior written consent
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
    x-probed: https://yuzu.health
  train_ai:
    stance: prohibited
    text: Yuzu Health's AI service providers do not use Yuzu Health data, including Member Data and PHI, to train, fine-tune, or develop their foundation or other generally available models.
  train_genai:
    stance: prohibited
    text: Yuzu Health's AI service providers do not use Yuzu Health data, including Member Data and PHI, to train, fine-tune, or develop their foundation or other generally available models.
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Yuzu Health
provenance_date: '2026-11-10'
provider_name: Yuzu Health
provider_slug: yuzu-health
slug: yuzu-health-ai-preferences
source_date: '2026-11-10'
source_filename: yuzu-health-ai-preferences.yml
source_heading: AI Preferences
source_page: https://yuzu.health/legal/terms-of-service
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Yuzu Health\naid: yuzu-health\nurl: https://yuzu.health/legal/terms-of-service\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: Yuzu Health's AI service providers do not use Yuzu Health data, including Member Data and PHI, to train,\n    fine-tune, or develop their foundation or other generally available models.\ntrain_genai:\n  stance: prohibited\n  text: Yuzu Health's AI service providers do not use Yuzu Health data, including Member Data and PHI, to train,\n    fine-tune, or develop their foundation or other generally available models.\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n\
  \  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: use any robot, spider, scraper, or other automated means to access, extract, or compile data from the Platform,\n    systematically retrieve Platform content, or create or compile any collection, compilation, database, or directory,\n    without Yuzu Health's prior written consent\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://yuzu.health\n"
source_yaml_url: https://artifacts.apis.io/yuzu-health/ai-preferences/yuzu-health-ai-preferences.yml
stated_fields:
- train_ai
- train_genai
- agent_actions
summary_line: 3 quoted statements, read from Yuzu Health's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Health
- Healthcare
- Insurance
- Health Plans
- Benefits Administration
- Claims
- Enrollment
- Payers
- Self-Funded
---
