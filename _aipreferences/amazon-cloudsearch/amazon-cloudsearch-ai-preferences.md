---
api_specs:
- filename: amazon-cloudsearch-domains-api-openapi.yml
  format: yaml
  label: Amazon CloudSearch Domains API
  slug: amazon-cloudsearch-domains-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-cloudsearch/openapi/amazon-cloudsearch-domains-api-openapi.yml
- filename: amazon-cloudsearch-index-fields-api-openapi.yml
  format: yaml
  label: Amazon CloudSearch Index Fields API
  slug: amazon-cloudsearch-index-fields-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-cloudsearch/openapi/amazon-cloudsearch-index-fields-api-openapi.yml
- filename: amazon-cloudsearch-operations-api-openapi.yml
  format: yaml
  label: Amazon CloudSearch Cloudsearch Operations API
  slug: amazon-cloudsearch-operations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-cloudsearch/openapi/amazon-cloudsearch-operations-api-openapi.yml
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
    text: If you use any artificial intelligence and machine learning Services, features, and functionality (including third-party models) that we provide, it’s your responsibility to ensure that your use complies with all applicable laws, rules, and regulations
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: null
    x-probed: https://aws.amazon.com
  train_ai:
    stance: conditional
    text: You may instruct AWS not to use and store your Amazon CloudWatch ML Content as described in the prior sentence by configuring an AI services opt-out policy using AWS Organizations.
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Amazon CloudSearch
provenance_date: '2026-11-09'
provider_name: Amazon CloudSearch
provider_slug: amazon-cloudsearch
slug: amazon-cloudsearch-ai-preferences
source_date: '2026-11-09'
source_filename: amazon-cloudsearch-ai-preferences.yml
source_heading: AI Preferences
source_page: https://aws.amazon.com/service-terms/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Amazon CloudSearch\naid: amazon-cloudsearch\nurl: https://aws.amazon.com/service-terms/\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\n  truncated: true\ntrain_ai:\n  stance: conditional\n  text: You may instruct AWS not to use and store your Amazon CloudWatch ML Content as described in the prior sentence\n    by configuring an AI services opt-out policy using AWS Organizations.\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: conditional\n  text: If you use any artificial intelligence and machine learning Services, features, and functionality (including\n    third-party models) that we provide, it’s your\
  \ responsibility to ensure that your use complies with all applicable\n    laws, rules, and regulations\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: unstated\n  text: null\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://aws.amazon.com\n"
source_yaml_url: https://artifacts.apis.io/amazon-cloudsearch/ai-preferences/amazon-cloudsearch-ai-preferences.yml
stated_fields:
- train_ai
- ai_use
summary_line: 2 quoted statements, read from Amazon CloudSearch's own page on 2026-11-09.
synthetic: false
tags:
- Amazon Web Services
- Cloud Search
- Search
- Full-Text Search
- Managed
---
