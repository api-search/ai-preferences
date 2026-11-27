---
api_specs:
- filename: amazon-personalize-datasets-api-openapi.yml
  format: yaml
  label: Amazon Personalize Datasets API
  slug: amazon-personalize-datasets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-personalize/openapi/amazon-personalize-datasets-api-openapi.yml
- filename: amazon-personalize-batch-inference-job-api-openapi.yml
  format: yaml
  label: Amazon Personalize Personalize Batch Inference Job API
  slug: amazon-personalize-batch-inference-job-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-personalize/openapi/amazon-personalize-batch-inference-job-api-openapi.yml
- filename: amazon-personalize-batch-segment-job-api-openapi.yml
  format: yaml
  label: Amazon Personalize Personalize Batch Segment Job API
  slug: amazon-personalize-batch-segment-job-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-personalize/openapi/amazon-personalize-batch-segment-job-api-openapi.yml
- filename: amazon-personalize-campaign-api-openapi.yml
  format: yaml
  label: Amazon Personalize Personalize Campaign API
  slug: amazon-personalize-campaign-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-personalize/openapi/amazon-personalize-campaign-api-openapi.yml
- filename: amazon-personalize-data-deletion-job-api-openapi.yml
  format: yaml
  label: Amazon Personalize Personalize Data Deletion Job API
  slug: amazon-personalize-data-deletion-job-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-personalize/openapi/amazon-personalize-data-deletion-job-api-openapi.yml
- filename: amazon-personalize-dataset-export-job-api-openapi.yml
  format: yaml
  label: Amazon Personalize Personalize Dataset Export Job API
  slug: amazon-personalize-dataset-export-job-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-personalize/openapi/amazon-personalize-dataset-export-job-api-openapi.yml
- filename: amazon-personalize-dataset-group-api-openapi.yml
  format: yaml
  label: Amazon Personalize Personalize Dataset Group API
  slug: amazon-personalize-dataset-group-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-personalize/openapi/amazon-personalize-dataset-group-api-openapi.yml
- filename: amazon-personalize-dataset-import-job-api-openapi.yml
  format: yaml
  label: Amazon Personalize Personalize Dataset Import Job API
  slug: amazon-personalize-dataset-import-job-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-personalize/openapi/amazon-personalize-dataset-import-job-api-openapi.yml
- filename: amazon-personalize-event-tracker-api-openapi.yml
  format: yaml
  label: Amazon Personalize Personalize Event Tracker API
  slug: amazon-personalize-event-tracker-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-personalize/openapi/amazon-personalize-event-tracker-api-openapi.yml
- filename: amazon-personalize-filter-api-openapi.yml
  format: yaml
  label: Amazon Personalize Personalize Filter API
  slug: amazon-personalize-filter-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-personalize/openapi/amazon-personalize-filter-api-openapi.yml
- filename: amazon-personalize-metric-attribution-api-openapi.yml
  format: yaml
  label: Amazon Personalize Personalize Metric Attribution API
  slug: amazon-personalize-metric-attribution-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-personalize/openapi/amazon-personalize-metric-attribution-api-openapi.yml
- filename: amazon-personalize-operations-api-openapi.yml
  format: yaml
  label: Amazon Personalize Personalize Operations API
  slug: amazon-personalize-operations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-personalize/openapi/amazon-personalize-operations-api-openapi.yml
- filename: amazon-personalize-recommender-api-openapi.yml
  format: yaml
  label: Amazon Personalize Personalize Recommender API
  slug: amazon-personalize-recommender-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-personalize/openapi/amazon-personalize-recommender-api-openapi.yml
- filename: amazon-personalize-schema-api-openapi.yml
  format: yaml
  label: Amazon Personalize Personalize Schema API
  slug: amazon-personalize-schema-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-personalize/openapi/amazon-personalize-schema-api-openapi.yml
- filename: amazon-personalize-solution-api-openapi.yml
  format: yaml
  label: Amazon Personalize Personalize Solution API
  slug: amazon-personalize-solution-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-personalize/openapi/amazon-personalize-solution-api-openapi.yml
- filename: amazon-personalize-solution-version-api-openapi.yml
  format: yaml
  label: Amazon Personalize Personalize Solution Version API
  slug: amazon-personalize-solution-version-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-personalize/openapi/amazon-personalize-solution-version-api-openapi.yml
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
    stance: conditional
    text: To improve performance, such services may use cross-region inference, using the optimal AWS Region to process your Content when running model inference.
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: null
    x-probed: https://aws.amazon.com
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
name: Amazon Personalize
provenance_date: '2026-11-09'
provider_name: Amazon Personalize
provider_slug: amazon-personalize
slug: amazon-personalize-ai-preferences
source_date: '2026-11-09'
source_filename: amazon-personalize-ai-preferences.yml
source_heading: AI Preferences
source_page: https://aws.amazon.com/service-terms/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Amazon Personalize\naid: amazon-personalize\nurl: https://aws.amazon.com/service-terms/\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\n  truncated: true\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: conditional\n  text: To improve performance, such services may use cross-region inference, using the optimal AWS Region to process\n    your Content when running model inference.\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: unstated\n  text: null\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n\
  \  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://aws.amazon.com\n"
source_yaml_url: https://artifacts.apis.io/amazon-personalize/ai-preferences/amazon-personalize-ai-preferences.yml
stated_fields:
- ai_use
summary_line: 1 quoted statement, read from Amazon Personalize's own page on 2026-11-09.
synthetic: false
tags:
- Artificial Intelligence
- Amazon Web Services
- Customer Experience
- Machine Learning
- Personalization
- Recommendations
---
