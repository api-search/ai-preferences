---
api_specs:
- filename: nayya-benefits-api-openapi.yml
  format: yaml
  label: Nayya Benefits API
  slug: nayya-benefits-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nayya/openapi/nayya-benefits-api-openapi.yml
- filename: nayya-carriers-api-openapi.yml
  format: yaml
  label: Nayya Carriers API
  slug: nayya-carriers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nayya/openapi/nayya-carriers-api-openapi.yml
- filename: nayya-connections-api-openapi.yml
  format: yaml
  label: Nayya Connections API
  slug: nayya-connections-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nayya/openapi/nayya-connections-api-openapi.yml
- filename: nayya-dependents-api-openapi.yml
  format: yaml
  label: Nayya Dependents API
  slug: nayya-dependents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nayya/openapi/nayya-dependents-api-openapi.yml
- filename: nayya-employees-api-openapi.yml
  format: yaml
  label: Nayya Employees API
  slug: nayya-employees-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nayya/openapi/nayya-employees-api-openapi.yml
- filename: nayya-employers-api-openapi.yml
  format: yaml
  label: Nayya Employers API
  slug: nayya-employers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nayya/openapi/nayya-employers-api-openapi.yml
- filename: nayya-enrollments-api-openapi.yml
  format: yaml
  label: Nayya Enrollments API
  slug: nayya-enrollments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nayya/openapi/nayya-enrollments-api-openapi.yml
- filename: nayya-recommendations-api-openapi.yml
  format: yaml
  label: Nayya Recommendations API
  slug: nayya-recommendations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nayya/openapi/nayya-recommendations-api-openapi.yml
- filename: nayya-rule-templates-api-openapi.yml
  format: yaml
  label: Nayya Rule Templates API
  slug: nayya-rule-templates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nayya/openapi/nayya-rule-templates-api-openapi.yml
- filename: nayya-snapshots-api-openapi.yml
  format: yaml
  label: Nayya Snapshots API
  slug: nayya-snapshots-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nayya/openapi/nayya-snapshots-api-openapi.yml
- filename: nayya-token-api-openapi.yml
  format: yaml
  label: Nayya Token API
  slug: nayya-token-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nayya/openapi/nayya-token-api-openapi.yml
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
    llms_txt_url: null
    x-probed: https://nayya.com
  train_ai:
    stance: prohibited
    text: using AI-powered features to build or train competing models or services in violation of these Terms
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Nayya
provenance_date: '2026-11-10'
provider_name: Nayya
provider_slug: nayya
slug: nayya-ai-preferences
source_date: '2026-11-10'
source_filename: nayya-ai-preferences.yml
source_heading: AI Preferences
source_page: https://legal.nayya.com/end-user-terms/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Nayya\naid: nayya\nurl: https://legal.nayya.com/end-user-terms/\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: using AI-powered features to build or train competing models or services in violation of these Terms\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: unstated\n  text: null\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://nayya.com\n"
source_yaml_url: https://artifacts.apis.io/nayya/ai-preferences/nayya-ai-preferences.yml
stated_fields:
- train_ai
summary_line: 1 quoted statement, read from Nayya's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Employee Benefits
- Insurance
- Insurtech
- Health
- Decision Support
- Human Resources
- Enrollment
- Recommendations
- Artificial Intelligence
---
