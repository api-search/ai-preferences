---
api_specs:
- filename: evidentagents-com-demands-api-openapi.yml
  format: yaml
  label: Evident Demands API
  slug: evidentagents-com-demands-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/evidentagents-com/openapi/evidentagents-com-demands-api-openapi.yml
- filename: evidentagents-com-personal-api-openapi.yml
  format: yaml
  label: Evident Personal API
  slug: evidentagents-com-personal-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/evidentagents-com/openapi/evidentagents-com-personal-api-openapi.yml
- filename: evidentagents-com-quality-api-openapi.yml
  format: yaml
  label: Evident Quality API
  slug: evidentagents-com-quality-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/evidentagents-com/openapi/evidentagents-com-quality-api-openapi.yml
- filename: evidentagents-com-service-config-api-openapi.yml
  format: yaml
  label: Evident Service Config API
  slug: evidentagents-com-service-config-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/evidentagents-com/openapi/evidentagents-com-service-config-api-openapi.yml
- filename: evidentagents-com-service-feedback-api-openapi.yml
  format: yaml
  label: Evident Service Feedback API
  slug: evidentagents-com-service-feedback-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/evidentagents-com/openapi/evidentagents-com-service-feedback-api-openapi.yml
- filename: evidentagents-com-services-api-openapi.yml
  format: yaml
  label: Evident Services API
  slug: evidentagents-com-services-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/evidentagents-com/openapi/evidentagents-com-services-api-openapi.yml
- filename: evidentagents-com-task-benchmarks-api-openapi.yml
  format: yaml
  label: Evident Task Benchmarks API
  slug: evidentagents-com-task-benchmarks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/evidentagents-com/openapi/evidentagents-com-task-benchmarks-api-openapi.yml
- filename: evidentagents-com-task-canaries-api-openapi.yml
  format: yaml
  label: Evident Task Canaries API
  slug: evidentagents-com-task-canaries-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/evidentagents-com/openapi/evidentagents-com-task-canaries-api-openapi.yml
- filename: evidentagents-com-task-candidates-api-openapi.yml
  format: yaml
  label: Evident Task Candidates API
  slug: evidentagents-com-task-candidates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/evidentagents-com/openapi/evidentagents-com-task-candidates-api-openapi.yml
- filename: evidentagents-com-task-contract-api-openapi.yml
  format: yaml
  label: Evident Task Contract API
  slug: evidentagents-com-task-contract-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/evidentagents-com/openapi/evidentagents-com-task-contract-api-openapi.yml
- filename: evidentagents-com-task-execute-api-openapi.yml
  format: yaml
  label: Evident Task Execute API
  slug: evidentagents-com-task-execute-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/evidentagents-com/openapi/evidentagents-com-task-execute-api-openapi.yml
- filename: evidentagents-com-task-match-api-openapi.yml
  format: yaml
  label: Evident Task Match API
  slug: evidentagents-com-task-match-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/evidentagents-com/openapi/evidentagents-com-task-match-api-openapi.yml
- filename: evidentagents-com-task-plan-api-openapi.yml
  format: yaml
  label: Evident Task Plan API
  slug: evidentagents-com-task-plan-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/evidentagents-com/openapi/evidentagents-com-task-plan-api-openapi.yml
- filename: evidentagents-com-task-schema-api-openapi.yml
  format: yaml
  label: Evident Task Schema API
  slug: evidentagents-com-task-schema-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/evidentagents-com/openapi/evidentagents-com-task-schema-api-openapi.yml
- filename: evidentagents-com-workspace-api-openapi.yml
  format: yaml
  label: Evident Workspace API
  slug: evidentagents-com-workspace-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/evidentagents-com/openapi/evidentagents-com-workspace-api-openapi.yml
claim_count: 3
description: ''
doc:
  agent_actions:
    stance: conditional
    text: A preparation token authorizes one proposed draft and evidence upload for one hour; it cannot confirm, publish, or read private documents.
  agent_onboarding:
    stance: conditional
    text: Review client details before granting access.
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: allowed
    text: Public merchant and review pages may be indexed and cited by search services and Agents.
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: https://evidentagents.com/llms.txt
    x-probed: https://evidentagents.com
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
name: Evident
provenance_date: '2026-11-09'
provider_name: Evident
provider_slug: evidentagents-com
slug: evidentagents-com-ai-preferences
source_date: '2026-11-09'
source_filename: evidentagents-com-ai-preferences.yml
source_heading: AI Preferences
source_page: https://evidentagents.com/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Evident\naid: evidentagents-com\nurl: https://evidentagents.com/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: allowed\n  text: Public merchant and review pages may be indexed and cited by search services and Agents.\nagent_onboarding:\n  stance: conditional\n  text: Review client details before granting access.\nagent_actions:\n  stance: conditional\n  text: A preparation token authorizes one proposed draft and evidence upload for one hour; it cannot confirm, publish,\n    or read private documents.\nagent_purchases:\n\
  \  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://evidentagents.com/llms.txt\n  x-probed: https://evidentagents.com\n"
source_yaml_url: https://artifacts.apis.io/evidentagents-com/ai-preferences/evidentagents-com-ai-preferences.yml
stated_fields:
- ai_use
- agent_onboarding
- agent_actions
summary_line: 3 quoted statements, read from Evident's own page on 2026-11-09.
synthetic: false
tags:
- Artificial Intelligence
- Agents
- Tools
- Marketplace
- Search
---
