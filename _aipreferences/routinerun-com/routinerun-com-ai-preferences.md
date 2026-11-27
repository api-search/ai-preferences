---
api_specs:
- filename: routinerun-com-events-api-openapi.yml
  format: yaml
  label: routinerun-com Events API
  slug: routinerun-com-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/routinerun-com/openapi/routinerun-com-events-api-openapi.yml
- filename: routinerun-com-runs-api-openapi.yml
  format: yaml
  label: routinerun-com Runs API
  slug: routinerun-com-runs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/routinerun-com/openapi/routinerun-com-runs-api-openapi.yml
- filename: routinerun-com-commands-api-openapi.yml
  format: yaml
  label: routinerun-com Commands API
  slug: routinerun-com-commands-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/routinerun-com/openapi/routinerun-com-commands-api-openapi.yml
- filename: routinerun-com-history-api-openapi.yml
  format: yaml
  label: routinerun-com History API
  slug: routinerun-com-history-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/routinerun-com/openapi/routinerun-com-history-api-openapi.yml
- filename: routinerun-com-pagerduty-api-openapi.yml
  format: yaml
  label: routinerun-com Pagerduty API
  slug: routinerun-com-pagerduty-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/routinerun-com/openapi/routinerun-com-pagerduty-api-openapi.yml
- filename: routinerun-com-routines-api-openapi.yml
  format: yaml
  label: routinerun-com Routines API
  slug: routinerun-com-routines-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/routinerun-com/openapi/routinerun-com-routines-api-openapi.yml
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
    stance: allowed
    text: The app can draft a routine from a sentence, using the model on your phone, Apple’s cloud, or an assistant you pick.
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: https://routinerun.com/llms.txt
    x-probed: https://routinerun.com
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
name: routinerun-com
provenance_date: '2026-11-10'
provider_name: routinerun-com
provider_slug: routinerun-com
slug: routinerun-com-ai-preferences
source_date: '2026-11-10'
source_filename: routinerun-com-ai-preferences.yml
source_heading: AI Preferences
source_page: https://routinerun.com/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: routinerun-com\naid: routinerun-com\nurl: https://routinerun.com/terms\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: allowed\n  text: The app can draft a routine from a sentence, using the model on your phone, Apple’s cloud, or an assistant\n    you pick.\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: unstated\n  text: null\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://routinerun.com/llms.txt\n\
  \  x-probed: https://routinerun.com\n"
source_yaml_url: https://artifacts.apis.io/routinerun-com/ai-preferences/routinerun-com-ai-preferences.yml
stated_fields:
- ai_use
summary_line: 1 quoted statement, read from routinerun-com's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Automation
- Productivity
- Task Management
- No-Code
---
