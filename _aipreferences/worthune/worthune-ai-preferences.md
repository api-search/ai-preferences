---
api_specs:
- filename: worthune-book-scan-api-openapi.yml
  format: yaml
  label: Worthune Book Scan API
  slug: worthune-book-scan-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/worthune/openapi/worthune-book-scan-api-openapi.yml
- filename: worthune-decisions-api-openapi.yml
  format: yaml
  label: Worthune Decisions API
  slug: worthune-decisions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/worthune/openapi/worthune-decisions-api-openapi.yml
- filename: worthune-embed-tokens-api-openapi.yml
  format: yaml
  label: Worthune Embed Tokens API
  slug: worthune-embed-tokens-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/worthune/openapi/worthune-embed-tokens-api-openapi.yml
- filename: worthune-evals-api-openapi.yml
  format: yaml
  label: Worthune Evals API
  slug: worthune-evals-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/worthune/openapi/worthune-evals-api-openapi.yml
- filename: worthune-grade-api-openapi.yml
  format: yaml
  label: Worthune Grade API
  slug: worthune-grade-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/worthune/openapi/worthune-grade-api-openapi.yml
- filename: worthune-households-api-openapi.yml
  format: yaml
  label: Worthune Households API
  slug: worthune-households-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/worthune/openapi/worthune-households-api-openapi.yml
- filename: worthune-models-api-openapi.yml
  format: yaml
  label: Worthune Models API
  slug: worthune-models-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/worthune/openapi/worthune-models-api-openapi.yml
- filename: worthune-openapi-json-api-openapi.yml
  format: yaml
  label: Worthune Openapi.json API
  slug: worthune-openapi-json-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/worthune/openapi/worthune-openapi-json-api-openapi.yml
- filename: worthune-project-api-openapi.yml
  format: yaml
  label: Worthune Project API
  slug: worthune-project-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/worthune/openapi/worthune-project-api-openapi.yml
- filename: worthune-records-api-openapi.yml
  format: yaml
  label: Worthune Records API
  slug: worthune-records-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/worthune/openapi/worthune-records-api-openapi.yml
- filename: worthune-telemetry-api-openapi.yml
  format: yaml
  label: Worthune Telemetry API
  slug: worthune-telemetry-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/worthune/openapi/worthune-telemetry-api-openapi.yml
- filename: worthune-verify-api-openapi.yml
  format: yaml
  label: Worthune Verify API
  slug: worthune-verify-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/worthune/openapi/worthune-verify-api-openapi.yml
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
    llms_txt_url: https://worthune.com/llms.txt
    x-probed: https://worthune.com
  train_ai:
    stance: prohibited
    text: (g) use the Services to build or train a competing model catalog by systematic extraction beyond the published Specs and Eval Datasets.
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Worthune
provenance_date: '2026-11-10'
provider_name: Worthune
provider_slug: worthune
slug: worthune-ai-preferences
source_date: '2026-11-10'
source_filename: worthune-ai-preferences.yml
source_heading: AI Preferences
source_page: https://worthune.com/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Worthune\naid: worthune\nurl: https://worthune.com/terms\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: (g) use the Services to build or train a competing model catalog by systematic extraction beyond the published\n    Specs and Eval Datasets.\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: unstated\n  text: null\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://worthune.com/llms.txt\n\
  \  x-probed: https://worthune.com\n"
source_yaml_url: https://artifacts.apis.io/worthune/ai-preferences/worthune-ai-preferences.yml
stated_fields:
- train_ai
summary_line: 1 quoted statement, read from Worthune's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Finance
- WealthTech
- Platform
---
