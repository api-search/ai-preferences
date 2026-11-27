---
api_specs:
- filename: lambda-labs-asyncapi.yml
  format: yaml
  label: Lambda Inference API
  slug: inference-api
  spec_type: AsyncAPI
  url: https://artifacts.apis.io/lambda-labs/asyncapi/lambda-labs-asyncapi.yml
- filename: lambda-labs-audit-events-api-openapi.yml
  format: yaml
  label: Lambda Audit Events API
  slug: lambda-labs-audit-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lambda-labs/openapi/lambda-labs-audit-events-api-openapi.yml
- filename: lambda-labs-fabric-api-openapi.yml
  format: yaml
  label: Lambda Fabric API
  slug: lambda-labs-fabric-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lambda-labs/openapi/lambda-labs-fabric-api-openapi.yml
- filename: lambda-labs-filesystems-api-openapi.yml
  format: yaml
  label: Lambda Filesystems API
  slug: lambda-labs-filesystems-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lambda-labs/openapi/lambda-labs-filesystems-api-openapi.yml
- filename: lambda-labs-firewalls-api-openapi.yml
  format: yaml
  label: Lambda Firewalls API
  slug: lambda-labs-firewalls-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lambda-labs/openapi/lambda-labs-firewalls-api-openapi.yml
- filename: lambda-labs-images-api-openapi.yml
  format: yaml
  label: Lambda Images API
  slug: lambda-labs-images-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lambda-labs/openapi/lambda-labs-images-api-openapi.yml
- filename: lambda-labs-instances-api-openapi.yml
  format: yaml
  label: Lambda Instances API
  slug: lambda-labs-instances-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lambda-labs/openapi/lambda-labs-instances-api-openapi.yml
- filename: lambda-labs-regions-api-openapi.yml
  format: yaml
  label: Lambda Regions API
  slug: lambda-labs-regions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lambda-labs/openapi/lambda-labs-regions-api-openapi.yml
- filename: lambda-labs-ssh-keys-api-openapi.yml
  format: yaml
  label: Lambda SSH keys API
  slug: lambda-labs-ssh-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lambda-labs/openapi/lambda-labs-ssh-keys-api-openapi.yml
- filename: lambda-labs-support-tickets-api-openapi.yml
  format: yaml
  label: Lambda Support Tickets API
  slug: lambda-labs-support-tickets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lambda-labs/openapi/lambda-labs-support-tickets-api-openapi.yml
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: conditional
    text: web crawling which is not restricted to a rate so as not to impair or otherwise disrupt the servers being crawled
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
    llms_txt_url: https://lambda.com/llms.txt
    x-probed: https://lambda.ai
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
name: Lambda
provenance_date: '2026-11-09'
provider_name: Lambda
provider_slug: lambda-labs
slug: lambda-labs-ai-preferences
source_date: '2026-11-09'
source_filename: lambda-labs-ai-preferences.yml
source_heading: AI Preferences
source_page: https://lambda.com/legal/terms-of-service
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Lambda\naid: lambda-labs\nurl: https://lambda.com/legal/terms-of-service\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\n  truncated: true\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: conditional\n  text: web crawling which is not restricted to a rate so as not to impair or otherwise disrupt the servers being\n    crawled\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url:\
  \ https://lambda.com/llms.txt\n  x-probed: https://lambda.ai\n"
source_yaml_url: https://artifacts.apis.io/lambda-labs/ai-preferences/lambda-labs-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from Lambda's own page on 2026-11-09.
synthetic: false
tags:
- Artificial Intelligence
- Cloud
- Cluster
- Compute
- GPU
- Inference
- Machine Learning
- Real-Time
---
