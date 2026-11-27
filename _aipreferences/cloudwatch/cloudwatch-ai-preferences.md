---
api_specs:
- filename: cloudwatch-alarms-api-openapi.yml
  format: yaml
  label: AWS CloudWatch Alarms API
  slug: cloudwatch-alarms-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cloudwatch/openapi/cloudwatch-alarms-api-openapi.yml
- filename: cloudwatch-anomaly-detection-api-openapi.yml
  format: yaml
  label: AWS CloudWatch Anomaly Detection API
  slug: cloudwatch-anomaly-detection-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cloudwatch/openapi/cloudwatch-anomaly-detection-api-openapi.yml
- filename: cloudwatch-composite-alarms-api-openapi.yml
  format: yaml
  label: AWS CloudWatch Composite Alarms API
  slug: cloudwatch-composite-alarms-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cloudwatch/openapi/cloudwatch-composite-alarms-api-openapi.yml
- filename: cloudwatch-dashboards-api-openapi.yml
  format: yaml
  label: AWS CloudWatch Dashboards API
  slug: cloudwatch-dashboards-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cloudwatch/openapi/cloudwatch-dashboards-api-openapi.yml
- filename: cloudwatch-metric-streams-api-openapi.yml
  format: yaml
  label: AWS CloudWatch Metric Streams API
  slug: cloudwatch-metric-streams-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cloudwatch/openapi/cloudwatch-metric-streams-api-openapi.yml
- filename: cloudwatch-metrics-api-openapi.yml
  format: yaml
  label: AWS CloudWatch Metrics API
  slug: cloudwatch-metrics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cloudwatch/openapi/cloudwatch-metrics-api-openapi.yml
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
name: AWS CloudWatch
provenance_date: '2026-11-09'
provider_name: AWS CloudWatch
provider_slug: cloudwatch
slug: cloudwatch-ai-preferences
source_date: '2026-11-09'
source_filename: cloudwatch-ai-preferences.yml
source_heading: AI Preferences
source_page: https://aws.amazon.com/service-terms/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: AWS CloudWatch\naid: cloudwatch\nurl: https://aws.amazon.com/service-terms/\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\n  truncated: true\ntrain_ai:\n  stance: conditional\n  text: we may use and store your Amazon CloudWatch ML Content to develop and improve that functionality and its\n    underlying technologies\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: unstated\n  text: null\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url:\
  \ null\n  llms_txt_url: null\n  x-probed: https://aws.amazon.com\n"
source_yaml_url: https://artifacts.apis.io/cloudwatch/ai-preferences/cloudwatch-ai-preferences.yml
stated_fields:
- train_ai
summary_line: 1 quoted statement, read from AWS CloudWatch's own page on 2026-11-09.
synthetic: false
tags:
- Alarms
- Amazon Web Services
- Dashboards
- Logs
- Metrics
- Monitoring
- Observability
---
