---
api_specs:
- filename: amazon-lex-bots-api-openapi.yml
  format: yaml
  label: Amazon Lex Bots API
  slug: amazon-lex-bots-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-lex/openapi/amazon-lex-bots-api-openapi.yml
- filename: amazon-lex-builtins-api-openapi.yml
  format: yaml
  label: Amazon Lex Builtins API
  slug: amazon-lex-builtins-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-lex/openapi/amazon-lex-builtins-api-openapi.yml
- filename: amazon-lex-createuploadurl-api-openapi.yml
  format: yaml
  label: Amazon Lex Createuploadurl API
  slug: amazon-lex-createuploadurl-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-lex/openapi/amazon-lex-createuploadurl-api-openapi.yml
- filename: amazon-lex-exports-api-openapi.yml
  format: yaml
  label: Amazon Lex Exports API
  slug: amazon-lex-exports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-lex/openapi/amazon-lex-exports-api-openapi.yml
- filename: amazon-lex-imports-api-openapi.yml
  format: yaml
  label: Amazon Lex Imports API
  slug: amazon-lex-imports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-lex/openapi/amazon-lex-imports-api-openapi.yml
- filename: amazon-lex-policy-api-openapi.yml
  format: yaml
  label: Amazon Lex Policy API
  slug: amazon-lex-policy-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-lex/openapi/amazon-lex-policy-api-openapi.yml
- filename: amazon-lex-tags-api-openapi.yml
  format: yaml
  label: Amazon Lex Tags API
  slug: amazon-lex-tags-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-lex/openapi/amazon-lex-tags-api-openapi.yml
- filename: amazon-lex-testexecutions-api-openapi.yml
  format: yaml
  label: Amazon Lex Testexecutions API
  slug: amazon-lex-testexecutions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-lex/openapi/amazon-lex-testexecutions-api-openapi.yml
- filename: amazon-lex-testsetdiscrepancy-api-openapi.yml
  format: yaml
  label: Amazon Lex Testsetdiscrepancy API
  slug: amazon-lex-testsetdiscrepancy-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-lex/openapi/amazon-lex-testsetdiscrepancy-api-openapi.yml
- filename: amazon-lex-testsetgenerations-api-openapi.yml
  format: yaml
  label: Amazon Lex Testsetgenerations API
  slug: amazon-lex-testsetgenerations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-lex/openapi/amazon-lex-testsetgenerations-api-openapi.yml
- filename: amazon-lex-testsets-api-openapi.yml
  format: yaml
  label: Amazon Lex Testsets API
  slug: amazon-lex-testsets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-lex/openapi/amazon-lex-testsets-api-openapi.yml
- filename: amazon-lex-aliases-api-openapi.yml
  format: yaml
  label: Amazon Lex Lex Aliases API
  slug: amazon-lex-aliases-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-lex/openapi/amazon-lex-aliases-api-openapi.yml
- filename: amazon-lex-channels-api-openapi.yml
  format: yaml
  label: Amazon Lex Lex Channels API
  slug: amazon-lex-channels-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-lex/openapi/amazon-lex-channels-api-openapi.yml
- filename: amazon-lex-migrations-api-openapi.yml
  format: yaml
  label: Amazon Lex Lex Migrations API
  slug: amazon-lex-migrations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-lex/openapi/amazon-lex-migrations-api-openapi.yml
- filename: amazon-lex-operations-api-openapi.yml
  format: yaml
  label: Amazon Lex Lex Operations API
  slug: amazon-lex-operations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-lex/openapi/amazon-lex-operations-api-openapi.yml
- filename: amazon-lex-versions-api-openapi.yml
  format: yaml
  label: Amazon Lex Lex Versions API
  slug: amazon-lex-versions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-lex/openapi/amazon-lex-versions-api-openapi.yml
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
name: Amazon Lex
provenance_date: '2026-11-09'
provider_name: Amazon Lex
provider_slug: amazon-lex
slug: amazon-lex-ai-preferences
source_date: '2026-11-09'
source_filename: amazon-lex-ai-preferences.yml
source_heading: AI Preferences
source_page: https://aws.amazon.com/service-terms/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Amazon Lex\naid: amazon-lex\nurl: https://aws.amazon.com/service-terms/\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\n  truncated: true\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: conditional\n  text: To improve performance, such services may use cross-region inference, using the optimal AWS Region to process\n    your Content when running model inference.\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: unstated\n  text: null\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals:\
  \ false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://aws.amazon.com\n"
source_yaml_url: https://artifacts.apis.io/amazon-lex/ai-preferences/amazon-lex-ai-preferences.yml
stated_fields:
- ai_use
summary_line: 1 quoted statement, read from Amazon Lex's own page on 2026-11-09.
synthetic: false
tags:
- Artificial Intelligence
- Conversational AI
- Chatbots
- Natural Language Processing
- Speech
- Voice
- Contact Center
- Customer Service
- Amazon Web Services
---
