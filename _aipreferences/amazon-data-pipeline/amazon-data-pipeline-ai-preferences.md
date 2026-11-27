---
api_specs:
- filename: amazon-data-pipeline-pipeline-objects-api-openapi.yml
  format: yaml
  label: Amazon Data Pipeline Objects API
  slug: amazon-data-pipeline-pipeline-objects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-data-pipeline/openapi/amazon-data-pipeline-pipeline-objects-api-openapi.yml
- filename: amazon-data-pipeline-pipeline-runs-api-openapi.yml
  format: yaml
  label: Amazon Data Pipeline Runs API
  slug: amazon-data-pipeline-pipeline-runs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-data-pipeline/openapi/amazon-data-pipeline-pipeline-runs-api-openapi.yml
- filename: amazon-data-pipeline-pipelines-api-openapi.yml
  format: yaml
  label: Amazon Data Pipeline Pipelines API
  slug: amazon-data-pipeline-pipelines-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-data-pipeline/openapi/amazon-data-pipeline-pipelines-api-openapi.yml
- filename: amazon-data-pipeline-tags-api-openapi.yml
  format: yaml
  label: Amazon Data Pipeline Tags API
  slug: amazon-data-pipeline-tags-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-data-pipeline/openapi/amazon-data-pipeline-tags-api-openapi.yml
- filename: amazon-data-pipeline-operations-api-openapi.yml
  format: yaml
  label: Amazon Data Pipeline Data Pipeline Operations API
  slug: amazon-data-pipeline-operations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-data-pipeline/openapi/amazon-data-pipeline-operations-api-openapi.yml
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
    llms_txt_url: https://docs.aws.amazon.com/llms.txt
    x-probed: https://docs.aws.amazon.com
  train_ai:
    stance: conditional
    text: we may use and store your Amazon CloudWatch ML Content to develop and improve that functionality and its underlying technologies
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Amazon Data Pipeline
provenance_date: '2026-11-09'
provider_name: Amazon Data Pipeline
provider_slug: amazon-data-pipeline
slug: amazon-data-pipeline-ai-preferences
source_date: '2026-11-09'
source_filename: amazon-data-pipeline-ai-preferences.yml
source_heading: AI Preferences
source_page: https://aws.amazon.com/service-terms/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Amazon Data Pipeline\naid: amazon-data-pipeline\nurl: https://aws.amazon.com/service-terms/\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\n  truncated: true\ntrain_ai:\n  stance: conditional\n  text: we may use and store your Amazon CloudWatch ML Content to develop and improve that functionality and its\n    underlying technologies\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: unstated\n  text: null\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals:\
  \ false\n  ai_txt_url: null\n  llms_txt_url: https://docs.aws.amazon.com/llms.txt\n  x-probed: https://docs.aws.amazon.com\n"
source_yaml_url: https://artifacts.apis.io/amazon-data-pipeline/ai-preferences/amazon-data-pipeline-ai-preferences.yml
stated_fields:
- train_ai
summary_line: 1 quoted statement, read from Amazon Data Pipeline's own page on 2026-11-09.
synthetic: false
tags:
- Amazon Web Services
- Data Processing
- ETL
- Workflows
- Data Pipeline
- Automation
---
