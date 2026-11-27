---
api_specs:
- filename: choreo-alerts-api-openapi.yml
  format: yaml
  label: Choreo Alerts API
  slug: choreo-alerts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/choreo/openapi/choreo-alerts-api-openapi.yml
- filename: choreo-application-keys-api-openapi.yml
  format: yaml
  label: Choreo Application Keys API
  slug: choreo-application-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/choreo/openapi/choreo-application-keys-api-openapi.yml
- filename: choreo-applications-api-openapi.yml
  format: yaml
  label: Choreo Applications API
  slug: choreo-applications-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/choreo/openapi/choreo-applications-api-openapi.yml
- filename: choreo-builds-api-openapi.yml
  format: yaml
  label: Choreo Builds API
  slug: choreo-builds-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/choreo/openapi/choreo-builds-api-openapi.yml
- filename: choreo-business-plans-api-openapi.yml
  format: yaml
  label: Choreo Business Plans API
  slug: choreo-business-plans-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/choreo/openapi/choreo-business-plans-api-openapi.yml
- filename: choreo-components-api-openapi.yml
  format: yaml
  label: Choreo Components API
  slug: choreo-components-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/choreo/openapi/choreo-components-api-openapi.yml
- filename: choreo-deployments-api-openapi.yml
  format: yaml
  label: Choreo Deployments API
  slug: choreo-deployments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/choreo/openapi/choreo-deployments-api-openapi.yml
- filename: choreo-environments-api-openapi.yml
  format: yaml
  label: Choreo Environments API
  slug: choreo-environments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/choreo/openapi/choreo-environments-api-openapi.yml
- filename: choreo-errors-api-openapi.yml
  format: yaml
  label: Choreo Errors API
  slug: choreo-errors-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/choreo/openapi/choreo-errors-api-openapi.yml
- filename: choreo-latency-api-openapi.yml
  format: yaml
  label: Choreo Latency API
  slug: choreo-latency-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/choreo/openapi/choreo-latency-api-openapi.yml
- filename: choreo-logs-api-openapi.yml
  format: yaml
  label: Choreo Logs API
  slug: choreo-logs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/choreo/openapi/choreo-logs-api-openapi.yml
- filename: choreo-organizations-api-openapi.yml
  format: yaml
  label: Choreo Organizations API
  slug: choreo-organizations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/choreo/openapi/choreo-organizations-api-openapi.yml
- filename: choreo-projects-api-openapi.yml
  format: yaml
  label: Choreo Projects API
  slug: choreo-projects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/choreo/openapi/choreo-projects-api-openapi.yml
- filename: choreo-subscriptions-api-openapi.yml
  format: yaml
  label: Choreo Subscriptions API
  slug: choreo-subscriptions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/choreo/openapi/choreo-subscriptions-api-openapi.yml
- filename: choreo-usage-api-openapi.yml
  format: yaml
  label: Choreo Usage API
  slug: choreo-usage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/choreo/openapi/choreo-usage-api-openapi.yml
- filename: choreo-apis-api-openapi.yml
  format: yaml
  label: Choreo APIS API
  slug: choreo-apis-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/choreo/openapi/choreo-apis-api-openapi.yml
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: unstated
    text: null
  agent_onboarding:
    stance: prohibited
    text: You will not employ the use of automation, mashups, programs, robots or agents in the process of registering your account.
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
    llms_txt_url: https://wso2.com/llms.txt
    x-probed: https://wso2.com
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
name: Choreo
provenance_date: '2026-11-09'
provider_name: Choreo
provider_slug: choreo
slug: choreo-ai-preferences
source_date: '2026-11-09'
source_filename: choreo-ai-preferences.yml
source_heading: AI Preferences
source_page: https://wso2.com/terms-of-use/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Choreo\naid: choreo\nurl: https://wso2.com/terms-of-use/\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: prohibited\n  text: You will not employ the use of automation, mashups, programs, robots or agents in the process of registering\n    your account.\nagent_actions:\n  stance: unstated\n  text: null\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://wso2.com/llms.txt\n\
  \  x-probed: https://wso2.com\n"
source_yaml_url: https://artifacts.apis.io/choreo/ai-preferences/choreo-ai-preferences.yml
stated_fields:
- agent_onboarding
summary_line: 1 quoted statement, read from Choreo's own page on 2026-11-09.
synthetic: false
tags:
- Ai Apps
- API Management
- CI/CD
- Cloud-Native
- DevOps
- Developer Portal
- FinOps
- IDE
- Internal Developer Platform
- Kubernetes
- Lifecycle
- Observability
- Orchestration
- Platform Engineering
- Pro-Code-API-Composition
- Unified
- WSO2
- Workflows
---
