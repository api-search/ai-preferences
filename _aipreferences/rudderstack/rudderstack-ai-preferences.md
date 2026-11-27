---
api_specs:
- filename: rudderstack-event-streaming-asyncapi.yml
  format: yaml
  label: RudderStack Webhook Source API
  slug: rudderstack-webhook-source-api
  spec_type: AsyncAPI
  url: https://artifacts.apis.io/rudderstack/asyncapi/rudderstack-event-streaming-asyncapi.yml
- filename: rudderstack-http-api-api-openapi.yml
  format: yaml
  label: RudderStack HTTP API
  slug: rudderstack-http-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rudderstack/openapi/rudderstack-http-api-api-openapi.yml
- filename: rudderstack-internal-api-api-openapi.yml
  format: yaml
  label: RudderStack Internal API
  slug: rudderstack-internal-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rudderstack/openapi/rudderstack-internal-api-api-openapi.yml
claim_count: 3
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
    text: RudderStack may make available features of the Services that use machine learning, large language models, or similar technologies to generate outputs or perform tasks in response to User inputs
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: https://www.rudderstack.com/llms.txt
    x-probed: https://www.rudderstack.com
  train_ai:
    stance: prohibited
    text: RudderStack will not use Customer Data, Prompts, or Outputs to train or fine-tune any machine-learning or large-language model, and will not permit any third party to do so, except that RudderStack may use Product Telemetry and Platform Context for such purposes.
  train_genai:
    stance: prohibited
    text: RudderStack will not use Customer Data, Prompts, or Outputs to train or fine-tune any machine-learning or large-language model
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: RudderStack
provenance_date: '2026-11-10'
provider_name: RudderStack
provider_slug: rudderstack
slug: rudderstack-ai-preferences
source_date: '2026-11-10'
source_filename: rudderstack-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.rudderstack.com/terms-of-service/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: RudderStack\naid: rudderstack\nurl: https://www.rudderstack.com/terms-of-service/\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\n  truncated: true\ntrain_ai:\n  stance: prohibited\n  text: RudderStack will not use Customer Data, Prompts, or Outputs to train or fine-tune any machine-learning or\n    large-language model, and will not permit any third party to do so, except that RudderStack may use Product\n    Telemetry and Platform Context for such purposes.\ntrain_genai:\n  stance: prohibited\n  text: RudderStack will not use Customer Data, Prompts, or Outputs to train or fine-tune any machine-learning or\n    large-language\
  \ model\nai_use:\n  stance: conditional\n  text: RudderStack may make available features of the Services that use machine learning, large language models,\n    or similar technologies to generate outputs or perform tasks in response to User inputs\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: unstated\n  text: null\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://www.rudderstack.com/llms.txt\n  x-probed: https://www.rudderstack.com\n"
source_yaml_url: https://artifacts.apis.io/rudderstack/ai-preferences/rudderstack-ai-preferences.yml
stated_fields:
- train_ai
- train_genai
- ai_use
summary_line: 3 quoted statements, read from RudderStack's own page on 2026-11-10.
synthetic: false
tags:
- Customer Data Platform
- CDP
- Data Pipeline
- Open Source
- Event Streaming
- Reverse ETL
- Analytics
- Identity Resolution
---
