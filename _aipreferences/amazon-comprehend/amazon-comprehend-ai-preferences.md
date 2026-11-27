---
api_specs:
- filename: amazon-comprehend-amazon-comprehend-api-openapi.yml
  format: yaml
  label: Amazon Comprehend Amazon Comprehend API
  slug: amazon-comprehend-amazon-comprehend-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-comprehend/openapi/amazon-comprehend-amazon-comprehend-api-openapi.yml
- filename: amazon-comprehend-operations-api-openapi.yml
  format: yaml
  label: Amazon Comprehend Comprehend Operations API
  slug: amazon-comprehend-operations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-comprehend/openapi/amazon-comprehend-operations-api-openapi.yml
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
    text: it’s your responsibility to ensure that your use complies with all applicable laws, rules, and regulations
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
name: Amazon Comprehend
provenance_date: '2026-11-09'
provider_name: Amazon Comprehend
provider_slug: amazon-comprehend
slug: amazon-comprehend-ai-preferences
source_date: '2026-11-09'
source_filename: amazon-comprehend-ai-preferences.yml
source_heading: AI Preferences
source_page: https://aws.amazon.com/service-terms/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Amazon Comprehend\naid: amazon-comprehend\nurl: https://aws.amazon.com/service-terms/\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\n  truncated: true\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: conditional\n  text: it’s your responsibility to ensure that your use complies with all applicable laws, rules, and regulations\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: unstated\n  text: null\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url:\
  \ null\n  x-probed: https://aws.amazon.com\n"
source_yaml_url: https://artifacts.apis.io/amazon-comprehend/ai-preferences/amazon-comprehend-ai-preferences.yml
stated_fields:
- ai_use
summary_line: 1 quoted statement, read from Amazon Comprehend's own page on 2026-11-09.
synthetic: false
tags:
- Amazon Web Services
- Machine Learning
- Natural Language Processing
- Text Analysis
---
