---
api_specs:
- filename: knownwell-alignment-api-openapi.yml
  format: yaml
  label: Knownwell Alignment API
  slug: knownwell-alignment-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/knownwell/openapi/knownwell-alignment-api-openapi.yml
- filename: knownwell-api-keys-api-openapi.yml
  format: yaml
  label: Knownwell API Keys API
  slug: knownwell-api-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/knownwell/openapi/knownwell-api-keys-api-openapi.yml
- filename: knownwell-clients-api-openapi.yml
  format: yaml
  label: Knownwell Clients API
  slug: knownwell-clients-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/knownwell/openapi/knownwell-clients-api-openapi.yml
- filename: knownwell-documentation-api-openapi.yml
  format: yaml
  label: Knownwell Documentation API
  slug: knownwell-documentation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/knownwell/openapi/knownwell-documentation-api-openapi.yml
- filename: knownwell-health-api-openapi.yml
  format: yaml
  label: Knownwell Health API
  slug: knownwell-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/knownwell/openapi/knownwell-health-api-openapi.yml
- filename: knownwell-portfolios-api-openapi.yml
  format: yaml
  label: Knownwell Portfolios API
  slug: knownwell-portfolios-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/knownwell/openapi/knownwell-portfolios-api-openapi.yml
- filename: knownwell-root-api-openapi.yml
  format: yaml
  label: Knownwell Root API
  slug: knownwell-root-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/knownwell/openapi/knownwell-root-api-openapi.yml
- filename: knownwell-status-api-openapi.yml
  format: yaml
  label: Knownwell Status API
  slug: knownwell-status-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/knownwell/openapi/knownwell-status-api-openapi.yml
- filename: knownwell-streams-api-openapi.yml
  format: yaml
  label: Knownwell Streams API
  slug: knownwell-streams-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/knownwell/openapi/knownwell-streams-api-openapi.yml
- filename: knownwell-topics-api-openapi.yml
  format: yaml
  label: Knownwell Topics API
  slug: knownwell-topics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/knownwell/openapi/knownwell-topics-api-openapi.yml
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
    stance: unstated
    text: null
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: https://knownwell.com/llms.txt
    x-probed: https://knownwell.com
  train_ai:
    stance: prohibited
    text: Knownwell further agrees it will not use or permit the use of any Customer Data for the purpose of training or improving large language models.
  train_genai:
    stance: prohibited
    text: Knownwell further agrees it will not use or permit the use of any Customer Data for the purpose of training or improving large language models.
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Knownwell
provenance_date: '2026-11-09'
provider_name: Knownwell
provider_slug: knownwell
slug: knownwell-ai-preferences
source_date: '2026-11-09'
source_filename: knownwell-ai-preferences.yml
source_heading: AI Preferences
source_page: https://knownwell.com/terms-of-service/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Knownwell\naid: knownwell\nurl: https://knownwell.com/terms-of-service/\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: Knownwell further agrees it will not use or permit the use of any Customer Data for the purpose of training\n    or improving large language models.\ntrain_genai:\n  stance: prohibited\n  text: Knownwell further agrees it will not use or permit the use of any Customer Data for the purpose of training\n    or improving large language models.\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: unstated\n\
  \  text: null\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://knownwell.com/llms.txt\n  x-probed: https://knownwell.com\n"
source_yaml_url: https://artifacts.apis.io/knownwell/ai-preferences/knownwell-ai-preferences.yml
stated_fields:
- train_ai
- train_genai
summary_line: 2 quoted statements, read from Knownwell's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Commercial Intelligence
- Client Intelligence
- Customer Success
- Revenue Operations
- Professional Services
- Artificial Intelligence
- Analytics
- CRM
- Churn Risk
---
