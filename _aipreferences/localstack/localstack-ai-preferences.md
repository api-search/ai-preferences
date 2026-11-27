---
api_specs:
- filename: localstack-aws-api-openapi.yml
  format: yaml
  label: LocalStack Aws API
  slug: localstack-aws-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/localstack/openapi/localstack-aws-api-openapi.yml
- filename: localstack-localstack-api-openapi.yml
  format: yaml
  label: LocalStack API
  slug: localstack-localstack-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/localstack/openapi/localstack-localstack-api-openapi.yml
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: by deploying spiders, web-bots, screen-scrapers, or web crawlers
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
    llms_txt_url: https://www.localstack.cloud/llms.txt
    x-probed: https://www.localstack.cloud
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
name: LocalStack
provenance_date: '2026-11-09'
provider_name: LocalStack
provider_slug: localstack
slug: localstack-ai-preferences
source_date: '2026-11-09'
source_filename: localstack-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.localstack.cloud/legal/msa
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: LocalStack\naid: localstack\nurl: https://www.localstack.cloud/legal/msa\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: by deploying spiders, web-bots, screen-scrapers, or web crawlers\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://www.localstack.cloud/llms.txt\n  x-probed: https://www.localstack.cloud\n"
source_yaml_url: https://artifacts.apis.io/localstack/ai-preferences/localstack-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from LocalStack's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Developer Tools
- Cloud
- Amazon Web Services
- Emulator
- Testing
- DevOps
- Serverless
- Infrastructure
---
