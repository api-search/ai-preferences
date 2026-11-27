---
api_specs:
- filename: amazon-global-accelerator-aws-global-accelerator-api-openapi.yml
  format: yaml
  label: Amazon Global Accelerator AWS Global Accelerator API
  slug: amazon-global-accelerator-aws-global-accelerator-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-global-accelerator/openapi/amazon-global-accelerator-aws-global-accelerator-api-openapi.yml
- filename: amazon-global-accelerator-cross-account-attachment-api-openapi.yml
  format: yaml
  label: Amazon Global Accelerator Global Accelerator Cross Account Attachment API
  slug: amazon-global-accelerator-cross-account-attachment-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-global-accelerator/openapi/amazon-global-accelerator-cross-account-attachment-api-openapi.yml
- filename: amazon-global-accelerator-operations-api-openapi.yml
  format: yaml
  label: Amazon Global Accelerator Global Accelerator Operations API
  slug: amazon-global-accelerator-operations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-global-accelerator/openapi/amazon-global-accelerator-operations-api-openapi.yml
claim_count: 2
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
    stance: conditional
    text: You agree and instruct that when using any Amazon CloudWatch ML Functionality, (a) we may use and store your Amazon CloudWatch ML Content to develop and improve that functionality and its underlying technologies
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Amazon Global Accelerator
provenance_date: '2026-11-09'
provider_name: Amazon Global Accelerator
provider_slug: amazon-global-accelerator
slug: amazon-global-accelerator-ai-preferences
source_date: '2026-11-09'
source_filename: amazon-global-accelerator-ai-preferences.yml
source_heading: AI Preferences
source_page: https://aws.amazon.com/service-terms/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Amazon Global Accelerator\naid: amazon-global-accelerator\nurl: https://aws.amazon.com/service-terms/\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\n  truncated: true\ntrain_ai:\n  stance: conditional\n  text: You agree and instruct that when using any Amazon CloudWatch ML Functionality, (a) we may use and store\n    your Amazon CloudWatch ML Content to develop and improve that functionality and its underlying technologies\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: conditional\n  text: To improve performance, such services may use cross-region inference, using the optimal AWS Region to process\n    your\
  \ Content when running model inference.\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: unstated\n  text: null\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://aws.amazon.com\n"
source_yaml_url: https://artifacts.apis.io/amazon-global-accelerator/ai-preferences/amazon-global-accelerator-ai-preferences.yml
stated_fields:
- train_ai
- ai_use
summary_line: 2 quoted statements, read from Amazon Global Accelerator's own page on 2026-11-09.
synthetic: false
tags:
- Availability
- Amazon Web Services
- CDN
- Global
- Load Balancing
- Networking
- Performance
---
