---
api_specs:
- filename: buildpulse-io-auth-api-openapi.yml
  format: yaml
  label: BuildPulse Auth API
  slug: buildpulse-io-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/buildpulse-io/openapi/buildpulse-io-auth-api-openapi.yml
- filename: buildpulse-io-badges-api-openapi.yml
  format: yaml
  label: BuildPulse Badges API
  slug: buildpulse-io-badges-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/buildpulse-io/openapi/buildpulse-io-badges-api-openapi.yml
- filename: buildpulse-io-flaky-api-openapi.yml
  format: yaml
  label: BuildPulse Flaky API
  slug: buildpulse-io-flaky-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/buildpulse-io/openapi/buildpulse-io-flaky-api-openapi.yml
- filename: buildpulse-io-health-api-openapi.yml
  format: yaml
  label: BuildPulse Health API
  slug: buildpulse-io-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/buildpulse-io/openapi/buildpulse-io-health-api-openapi.yml
- filename: buildpulse-io-submissions-api-openapi.yml
  format: yaml
  label: BuildPulse Submissions API
  slug: buildpulse-io-submissions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/buildpulse-io/openapi/buildpulse-io-submissions-api-openapi.yml
- filename: buildpulse-io-tests-api-openapi.yml
  format: yaml
  label: BuildPulse Tests API
  slug: buildpulse-io-tests-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/buildpulse-io/openapi/buildpulse-io-tests-api-openapi.yml
- filename: buildpulse-io-webhooks-api-openapi.yml
  format: yaml
  label: BuildPulse Webhooks API
  slug: buildpulse-io-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/buildpulse-io/openapi/buildpulse-io-webhooks-api-openapi.yml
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
    llms_txt_url: https://buildpulse.io/llms.txt
    x-probed: https://buildpulse.io
  train_ai:
    stance: conditional
    text: BuildPulse may collect, use, aggregate, de-identify, and/or anonymize (during and after the Term) information related to Customer’s use of the Services to train its models
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: BuildPulse
provenance_date: '2026-11-09'
provider_name: BuildPulse
provider_slug: buildpulse-io
slug: buildpulse-io-ai-preferences
source_date: '2026-11-09'
source_filename: buildpulse-io-ai-preferences.yml
source_heading: AI Preferences
source_page: https://buildpulse.io/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: BuildPulse\naid: buildpulse-io\nurl: https://buildpulse.io/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: conditional\n  text: BuildPulse may collect, use, aggregate, de-identify, and/or anonymize (during and after the Term) information\n    related to Customer’s use of the Services to train its models\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: unstated\n  text: null\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n\
  \  ai_txt_url: null\n  llms_txt_url: https://buildpulse.io/llms.txt\n  x-probed: https://buildpulse.io\n"
source_yaml_url: https://artifacts.apis.io/buildpulse-io/ai-preferences/buildpulse-io-ai-preferences.yml
stated_fields:
- train_ai
summary_line: 1 quoted statement, read from BuildPulse's own page on 2026-11-09.
synthetic: false
tags:
- CI
- DevOps
- Testing
- Artificial Intelligence
- Analytics
- Company
---
