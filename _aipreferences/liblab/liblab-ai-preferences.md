---
api_specs:
- filename: liblab-api-docs-api-openapi.yml
  format: yaml
  label: Liblab Api Docs API
  slug: liblab-api-docs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/liblab/openapi/liblab-api-docs-api-openapi.yml
- filename: liblab-api-json-api-openapi.yml
  format: yaml
  label: Liblab Api Json API
  slug: liblab-api-json-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/liblab/openapi/liblab-api-json-api-openapi.yml
- filename: liblab-collections-api-openapi.yml
  format: yaml
  label: Liblab Collections API
  slug: liblab-collections-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/liblab/openapi/liblab-collections-api-openapi.yml
- filename: liblab-docs-api-openapi.yml
  format: yaml
  label: Liblab Docs API
  slug: liblab-docs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/liblab/openapi/liblab-docs-api-openapi.yml
- filename: liblab-github-linguist-api-openapi.yml
  format: yaml
  label: Liblab Github Linguist API
  slug: liblab-github-linguist-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/liblab/openapi/liblab-github-linguist-api-openapi.yml
- filename: liblab-liblab-api-api-openapi.yml
  format: yaml
  label: Liblab Liblab API
  slug: liblab-liblab-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/liblab/openapi/liblab-liblab-api-api-openapi.yml
- filename: liblab-liblaber-api-openapi.yml
  format: yaml
  label: Liblab Liblaber API
  slug: liblab-liblaber-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/liblab/openapi/liblab-liblaber-api-openapi.yml
- filename: liblab-schema-api-openapi.yml
  format: yaml
  label: Liblab Schema API
  slug: liblab-schema-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/liblab/openapi/liblab-schema-api-openapi.yml
- filename: liblab-open-api-api-openapi.yml
  format: yaml
  label: Liblab Open API
  slug: liblab-open-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/liblab/openapi/liblab-open-api-api-openapi.yml
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: (ii) using any automated system, including without limitation “robots,” “spiders,” “offline readers,” etc., to access the Services;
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
    aipref_header: null
    content_signals: null
    llms_txt_url: https://liblab.com/llms.txt
    x-probed: https://liblab.com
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
name: Liblab
provenance_date: '2026-11-09'
provider_name: Liblab
provider_slug: liblab
slug: liblab-ai-preferences
source_date: '2026-11-09'
source_filename: liblab-ai-preferences.yml
source_heading: AI Preferences
source_page: https://liblab.com/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Liblab\naid: liblab\nurl: https://liblab.com/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: (ii) using any automated system, including without limitation “robots,” “spiders,” “offline readers,” etc.,\n    to access the Services;\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: null\n  content_signals: null\n  ai_txt_url: null\n  llms_txt_url: https://liblab.com/llms.txt\n\
  \  x-probed: https://liblab.com\n"
source_yaml_url: https://artifacts.apis.io/liblab/ai-preferences/liblab-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from Liblab's own page on 2026-11-09.
synthetic: false
tags:
- SDK
- SDK Generation
- Code Generation
- OpenAPI
- Developer Tools
- MCP
- AI Agents
- Postman
- Terraform
- Developer Experience
---
