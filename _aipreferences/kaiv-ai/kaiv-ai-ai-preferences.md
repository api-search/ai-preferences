---
api_specs:
- filename: kaiv-ai-account-api-openapi.yml
  format: yaml
  label: kaiv-ai Account API
  slug: kaiv-ai-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kaiv-ai/openapi/kaiv-ai-account-api-openapi.yml
- filename: kaiv-ai-activity-api-openapi.yml
  format: yaml
  label: kaiv-ai Activity API
  slug: kaiv-ai-activity-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kaiv-ai/openapi/kaiv-ai-activity-api-openapi.yml
- filename: kaiv-ai-changes-api-openapi.yml
  format: yaml
  label: kaiv-ai Changes API
  slug: kaiv-ai-changes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kaiv-ai/openapi/kaiv-ai-changes-api-openapi.yml
- filename: kaiv-ai-credentials-api-openapi.yml
  format: yaml
  label: kaiv-ai Credentials API
  slug: kaiv-ai-credentials-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kaiv-ai/openapi/kaiv-ai-credentials-api-openapi.yml
- filename: kaiv-ai-documents-api-openapi.yml
  format: yaml
  label: kaiv-ai Documents API
  slug: kaiv-ai-documents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kaiv-ai/openapi/kaiv-ai-documents-api-openapi.yml
- filename: kaiv-ai-keys-api-openapi.yml
  format: yaml
  label: kaiv-ai Keys API
  slug: kaiv-ai-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kaiv-ai/openapi/kaiv-ai-keys-api-openapi.yml
- filename: kaiv-ai-no-account-api-openapi.yml
  format: yaml
  label: kaiv-ai No account API
  slug: kaiv-ai-no-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kaiv-ai/openapi/kaiv-ai-no-account-api-openapi.yml
- filename: kaiv-ai-policies-api-openapi.yml
  format: yaml
  label: kaiv-ai Policies API
  slug: kaiv-ai-policies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kaiv-ai/openapi/kaiv-ai-policies-api-openapi.yml
- filename: kaiv-ai-servers-api-openapi.yml
  format: yaml
  label: kaiv-ai Servers API
  slug: kaiv-ai-servers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kaiv-ai/openapi/kaiv-ai-servers-api-openapi.yml
claim_count: 3
description: ''
doc:
  agent_actions:
    stance: conditional
    text: Create an MCP server from a public OpenAPI or Swagger spec without an account, using the Kaiva Bridge API or command-line tool.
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
    llms_txt_url: https://kaiv.ai/llms.txt
    x-probed: https://kaiv.ai
  train_ai:
    stance: prohibited
    text: Kaiva does not use Customer Data to train foundation models.
  train_genai:
    stance: prohibited
    text: Kaiva does not use Customer Data to train foundation models.
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: kaiv-ai
provenance_date: '2026-11-09'
provider_name: kaiv-ai
provider_slug: kaiv-ai
slug: kaiv-ai-ai-preferences
source_date: '2026-11-09'
source_filename: kaiv-ai-ai-preferences.yml
source_heading: AI Preferences
source_page: https://kaiv.ai/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: kaiv-ai\naid: kaiv-ai\nurl: https://kaiv.ai/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: Kaiva does not use Customer Data to train foundation models.\ntrain_genai:\n  stance: prohibited\n  text: Kaiva does not use Customer Data to train foundation models.\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: conditional\n  text: Create an MCP server from a public OpenAPI or Swagger spec without an account, using the Kaiva Bridge API\n    or command-line tool.\nagent_purchases:\n  stance: unstated\n  text: null\n\
  signals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://kaiv.ai/llms.txt\n  x-probed: https://kaiv.ai\n"
source_yaml_url: https://artifacts.apis.io/kaiv-ai/ai-preferences/kaiv-ai-ai-preferences.yml
stated_fields:
- train_ai
- train_genai
- agent_actions
summary_line: 3 quoted statements, read from kaiv-ai's own page on 2026-11-09.
synthetic: false
tags:
- Artificial Intelligence
- Infrastructure
- MCP
- Bridge
- Enterprise
- Developer Tools
---
