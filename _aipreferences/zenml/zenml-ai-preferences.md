---
api_specs:
- filename: zenml-artifacts-api-openapi.yml
  format: yaml
  label: ZenML Artifacts API
  slug: zenml-artifacts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zenml/openapi/zenml-artifacts-api-openapi.yml
- filename: zenml-auth-api-openapi.yml
  format: yaml
  label: ZenML Auth API
  slug: zenml-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zenml/openapi/zenml-auth-api-openapi.yml
- filename: zenml-deployments-api-openapi.yml
  format: yaml
  label: ZenML Deployments API
  slug: zenml-deployments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zenml/openapi/zenml-deployments-api-openapi.yml
- filename: zenml-models-api-openapi.yml
  format: yaml
  label: ZenML Models API
  slug: zenml-models-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zenml/openapi/zenml-models-api-openapi.yml
- filename: zenml-pipeline-runs-api-openapi.yml
  format: yaml
  label: ZenML Pipeline Runs API
  slug: zenml-pipeline-runs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zenml/openapi/zenml-pipeline-runs-api-openapi.yml
- filename: zenml-pipelines-api-openapi.yml
  format: yaml
  label: ZenML Pipelines API
  slug: zenml-pipelines-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zenml/openapi/zenml-pipelines-api-openapi.yml
- filename: zenml-projects-api-openapi.yml
  format: yaml
  label: ZenML Projects API
  slug: zenml-projects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zenml/openapi/zenml-projects-api-openapi.yml
- filename: zenml-schedules-api-openapi.yml
  format: yaml
  label: ZenML Schedules API
  slug: zenml-schedules-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zenml/openapi/zenml-schedules-api-openapi.yml
- filename: zenml-secrets-api-openapi.yml
  format: yaml
  label: ZenML Secrets API
  slug: zenml-secrets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zenml/openapi/zenml-secrets-api-openapi.yml
- filename: zenml-service-connectors-api-openapi.yml
  format: yaml
  label: ZenML Service Connectors API
  slug: zenml-service-connectors-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zenml/openapi/zenml-service-connectors-api-openapi.yml
- filename: zenml-stack-components-api-openapi.yml
  format: yaml
  label: ZenML Stack Components API
  slug: zenml-stack-components-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zenml/openapi/zenml-stack-components-api-openapi.yml
- filename: zenml-stacks-api-openapi.yml
  format: yaml
  label: ZenML Stacks API
  slug: zenml-stacks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zenml/openapi/zenml-stacks-api-openapi.yml
- filename: zenml-users-api-openapi.yml
  format: yaml
  label: ZenML Users API
  slug: zenml-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zenml/openapi/zenml-users-api-openapi.yml
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: allowed
    text: Your own agents, bots and scripts may use the Services through our APIs and SDKs. This is expected use, and you are responsible for it as for any other use under your account.
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: allowed
    text: OpenAI provides the large language models that power agents and their voice calls.
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: true
    llms_txt_url: https://www.zenml.io/llms.txt
    x-probed: https://www.zenml.io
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
name: ZenML
provenance_date: '2026-11-10'
provider_name: ZenML
provider_slug: zenml
slug: zenml-ai-preferences
source_date: '2026-11-10'
source_filename: zenml-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.zenml.io/terms-of-service
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: ZenML\naid: zenml\nurl: https://www.zenml.io/terms-of-service\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: allowed\n  text: OpenAI provides the large language models that power agents and their voice calls.\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: allowed\n  text: Your own agents, bots and scripts may use the Services through our APIs and SDKs. This is expected use,\n    and you are responsible for it as for any other use under your account.\nagent_purchases:\n  stance: unstated\n\
  \  text: null\nsignals:\n  aipref_header: false\n  content_signals: true\n  ai_txt_url: null\n  llms_txt_url: https://www.zenml.io/llms.txt\n  x-probed: https://www.zenml.io\n"
source_yaml_url: https://artifacts.apis.io/zenml/ai-preferences/zenml-ai-preferences.yml
stated_fields:
- ai_use
- agent_actions
summary_line: 2 quoted statements, read from ZenML's own page on 2026-11-10.
synthetic: false
tags:
- Artificial Intelligence
- Machine Learning
- MLOps
- LLMOps
- Pipelines
- Open Source
- Python
---
