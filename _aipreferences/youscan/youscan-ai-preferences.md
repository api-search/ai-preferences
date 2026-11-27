---
api_specs:
- filename: youscan-data-import-api-openapi.yml
  format: yaml
  label: YouScan Data Import API
  slug: youscan-data-import-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/youscan/openapi/youscan-data-import-api-openapi.yml
- filename: youscan-history-api-openapi.yml
  format: yaml
  label: YouScan History API
  slug: youscan-history-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/youscan/openapi/youscan-history-api-openapi.yml
- filename: youscan-mentions-api-openapi.yml
  format: yaml
  label: YouScan Mentions API
  slug: youscan-mentions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/youscan/openapi/youscan-mentions-api-openapi.yml
- filename: youscan-spaces-api-openapi.yml
  format: yaml
  label: YouScan Spaces API
  slug: youscan-spaces-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/youscan/openapi/youscan-spaces-api-openapi.yml
- filename: youscan-statistics-api-openapi.yml
  format: yaml
  label: YouScan Statistics API
  slug: youscan-statistics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/youscan/openapi/youscan-statistics-api-openapi.yml
- filename: youscan-tags-api-openapi.yml
  format: yaml
  label: YouScan Tags API
  slug: youscan-tags-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/youscan/openapi/youscan-tags-api-openapi.yml
- filename: youscan-topics-api-openapi.yml
  format: yaml
  label: YouScan Topics API
  slug: youscan-topics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/youscan/openapi/youscan-topics-api-openapi.yml
- filename: youscan-webhook-api-openapi.yml
  format: yaml
  label: YouScan Webhook API
  slug: youscan-webhook-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/youscan/openapi/youscan-webhook-api-openapi.yml
claim_count: 4
description: ''
doc:
  agent_actions:
    stance: conditional
    text: Using the API, Webhooks, or Company’s standard connectors for large-scale or automated data transfers to external services or platforms, except as expressly authorized by the applicable Order Form
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: conditional
    text: the Client may use generally available AI-enabled tools to analyze YouScan outputs solely for its internal business purposes, provided that
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: null
    x-probed: https://youscan.io
  train_ai:
    stance: prohibited
    text: The Client shall not use, and shall not permit any third party to use, any data, content, materials, exports, API outputs, reports, metadata, media links, public data, or other information obtained from or through the YouScan Services for the purpose of training, fine-tuning, developing, improving, benchmarking, validating, or creating any artificial intelligence, machine learning
  train_genai:
    stance: prohibited
    text: creating any artificial intelligence, machine learning, large language model, foundation model, data model, algorithm, classifier, or similar automated system, unless YouScan has expressly approved such use in writing.
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: YouScan
provenance_date: '2026-11-10'
provider_name: YouScan
provider_slug: youscan
slug: youscan-ai-preferences
source_date: '2026-11-10'
source_filename: youscan-ai-preferences.yml
source_heading: AI Preferences
source_page: https://youscan.io/terms-of-service/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: YouScan\naid: youscan\nurl: https://youscan.io/terms-of-service/\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\n  truncated: true\ntrain_ai:\n  stance: prohibited\n  text: The Client shall not use, and shall not permit any third party to use, any data, content, materials, exports,\n    API outputs, reports, metadata, media links, public data, or other information obtained from or through the\n    YouScan Services for the purpose of training, fine-tuning, developing, improving, benchmarking, validating,\n    or creating any artificial intelligence, machine learning\ntrain_genai:\n  stance: prohibited\n  text: creating any artificial\
  \ intelligence, machine learning, large language model, foundation model, data model,\n    algorithm, classifier, or similar automated system, unless YouScan has expressly approved such use in writing.\nai_use:\n  stance: conditional\n  text: the Client may use generally available AI-enabled tools to analyze YouScan outputs solely for its internal\n    business purposes, provided that\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: conditional\n  text: Using the API, Webhooks, or Company’s standard connectors for large-scale or automated data transfers to\n    external services or platforms, except as expressly authorized by the applicable Order Form\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://youscan.io\n"
source_yaml_url: https://artifacts.apis.io/youscan/ai-preferences/youscan-ai-preferences.yml
stated_fields:
- train_ai
- train_genai
- ai_use
- agent_actions
summary_line: 4 quoted statements, read from YouScan's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Social Media Listening
- Social Intelligence
- Consumer Insights
- Sentiment Analysis
- Media Monitoring
- Analytics
- Artificial Intelligence
---
