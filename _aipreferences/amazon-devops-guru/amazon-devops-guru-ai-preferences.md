---
api_specs:
- filename: amazon-devops-guru-accounts-api-openapi.yml
  format: yaml
  label: Amazon DevOps Guru Accounts API
  slug: amazon-devops-guru-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-devops-guru/openapi/amazon-devops-guru-accounts-api-openapi.yml
- filename: amazon-devops-guru-anomalies-api-openapi.yml
  format: yaml
  label: Amazon DevOps Guru Anomalies API
  slug: amazon-devops-guru-anomalies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-devops-guru/openapi/amazon-devops-guru-anomalies-api-openapi.yml
- filename: amazon-devops-guru-channels-api-openapi.yml
  format: yaml
  label: Amazon DevOps Guru Channels API
  slug: amazon-devops-guru-channels-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-devops-guru/openapi/amazon-devops-guru-channels-api-openapi.yml
- filename: amazon-devops-guru-cost-estimation-api-openapi.yml
  format: yaml
  label: Amazon DevOps Guru Cost Estimation API
  slug: amazon-devops-guru-cost-estimation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-devops-guru/openapi/amazon-devops-guru-cost-estimation-api-openapi.yml
- filename: amazon-devops-guru-event-sources-api-openapi.yml
  format: yaml
  label: Amazon DevOps Guru Event Sources API
  slug: amazon-devops-guru-event-sources-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-devops-guru/openapi/amazon-devops-guru-event-sources-api-openapi.yml
- filename: amazon-devops-guru-events-api-openapi.yml
  format: yaml
  label: Amazon DevOps Guru Events API
  slug: amazon-devops-guru-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-devops-guru/openapi/amazon-devops-guru-events-api-openapi.yml
- filename: amazon-devops-guru-feedback-api-openapi.yml
  format: yaml
  label: Amazon DevOps Guru Feedback API
  slug: amazon-devops-guru-feedback-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-devops-guru/openapi/amazon-devops-guru-feedback-api-openapi.yml
- filename: amazon-devops-guru-insights-api-openapi.yml
  format: yaml
  label: Amazon DevOps Guru Insights API
  slug: amazon-devops-guru-insights-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-devops-guru/openapi/amazon-devops-guru-insights-api-openapi.yml
- filename: amazon-devops-guru-list-log-anomalies-api-openapi.yml
  format: yaml
  label: Amazon DevOps Guru List Log Anomalies API
  slug: amazon-devops-guru-list-log-anomalies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-devops-guru/openapi/amazon-devops-guru-list-log-anomalies-api-openapi.yml
- filename: amazon-devops-guru-organization-api-openapi.yml
  format: yaml
  label: Amazon DevOps Guru Organization API
  slug: amazon-devops-guru-organization-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-devops-guru/openapi/amazon-devops-guru-organization-api-openapi.yml
- filename: amazon-devops-guru-recommendations-api-openapi.yml
  format: yaml
  label: Amazon DevOps Guru Recommendations API
  slug: amazon-devops-guru-recommendations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-devops-guru/openapi/amazon-devops-guru-recommendations-api-openapi.yml
- filename: amazon-devops-guru-resource-collections-api-openapi.yml
  format: yaml
  label: Amazon DevOps Guru Resource Collections API
  slug: amazon-devops-guru-resource-collections-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-devops-guru/openapi/amazon-devops-guru-resource-collections-api-openapi.yml
- filename: amazon-devops-guru-service-integrations-api-openapi.yml
  format: yaml
  label: Amazon DevOps Guru Service Integrations API
  slug: amazon-devops-guru-service-integrations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-devops-guru/openapi/amazon-devops-guru-service-integrations-api-openapi.yml
- filename: amazon-devops-guru-monitored-resources-api-openapi.yml
  format: yaml
  label: Amazon DevOps Guru Monitored Resources API
  slug: amazon-devops-guru-monitored-resources-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-devops-guru/openapi/amazon-devops-guru-monitored-resources-api-openapi.yml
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
    x-probed: https://aws.amazon.com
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
name: Amazon DevOps Guru
provenance_date: '2026-11-09'
provider_name: Amazon DevOps Guru
provider_slug: amazon-devops-guru
slug: amazon-devops-guru-ai-preferences
source_date: '2026-11-09'
source_filename: amazon-devops-guru-ai-preferences.yml
source_heading: AI Preferences
source_page: https://aws.amazon.com/service-terms/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Amazon DevOps Guru\naid: amazon-devops-guru\nurl: https://aws.amazon.com/service-terms/\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\n  truncated: true\ntrain_ai:\n  stance: conditional\n  text: we may use and store your Amazon CloudWatch ML Content to develop and improve that functionality and its\n    underlying technologies\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: unstated\n  text: null\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n\
  \  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://aws.amazon.com\n"
source_yaml_url: https://artifacts.apis.io/amazon-devops-guru/ai-preferences/amazon-devops-guru-ai-preferences.yml
stated_fields:
- train_ai
summary_line: 1 quoted statement, read from Amazon DevOps Guru's own page on 2026-11-09.
synthetic: false
tags:
- Anomaly Detection
- Amazon Web Services
- DevOps
- Machine Learning
- Operational Intelligence
---
