---
api_specs:
- filename: claix-dev-documento-a-json-api-openapi.yml
  format: yaml
  label: Claix Documento a JSON API
  slug: claix-dev-documento-a-json-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/claix-dev/openapi/claix-dev-documento-a-json-api-openapi.yml
- filename: claix-dev-espacios-de-conocimiento-api-openapi.yml
  format: yaml
  label: Claix Espacios de Conocimiento API
  slug: claix-dev-espacios-de-conocimiento-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/claix-dev/openapi/claix-dev-espacios-de-conocimiento-api-openapi.yml
- filename: claix-dev-excel-a-json-api-openapi.yml
  format: yaml
  label: Claix Excel a JSON API
  slug: claix-dev-excel-a-json-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/claix-dev/openapi/claix-dev-excel-a-json-api-openapi.yml
- filename: claix-dev-imagen-a-json-api-openapi.yml
  format: yaml
  label: Claix Imagen a JSON API
  slug: claix-dev-imagen-a-json-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/claix-dev/openapi/claix-dev-imagen-a-json-api-openapi.yml
- filename: claix-dev-json-a-excel-api-openapi.yml
  format: yaml
  label: Claix JSON a Excel API
  slug: claix-dev-json-a-excel-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/claix-dev/openapi/claix-dev-json-a-excel-api-openapi.yml
- filename: claix-dev-modo-agente-api-openapi.yml
  format: yaml
  label: Claix Modo Agente API
  slug: claix-dev-modo-agente-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/claix-dev/openapi/claix-dev-modo-agente-api-openapi.yml
- filename: claix-dev-pdf-a-json-api-openapi.yml
  format: yaml
  label: Claix PDF a JSON API
  slug: claix-dev-pdf-a-json-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/claix-dev/openapi/claix-dev-pdf-a-json-api-openapi.yml
- filename: claix-dev-schemas-api-openapi.yml
  format: yaml
  label: Claix Schemas API
  slug: claix-dev-schemas-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/claix-dev/openapi/claix-dev-schemas-api-openapi.yml
- filename: claix-dev-texto-a-json-api-openapi.yml
  format: yaml
  label: Claix Texto a JSON API
  slug: claix-dev-texto-a-json-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/claix-dev/openapi/claix-dev-texto-a-json-api-openapi.yml
- filename: claix-dev-ventana-de-contexto-api-openapi.yml
  format: yaml
  label: Claix Ventana de Contexto API
  slug: claix-dev-ventana-de-contexto-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/claix-dev/openapi/claix-dev-ventana-de-contexto-api-openapi.yml
- filename: claix-dev-audio-a-json-api-openapi.yml
  format: yaml
  label: Claix Audio a JSON API
  slug: claix-dev-audio-a-json-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/claix-dev/openapi/claix-dev-audio-a-json-api-openapi.yml
- filename: claix-dev-markdown-api-openapi.yml
  format: yaml
  label: Claix Markdown API
  slug: claix-dev-markdown-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/claix-dev/openapi/claix-dev-markdown-api-openapi.yml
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
    stance: unstated
    text: null
  signals:
    ai_txt_url: https://www.claix.dev/ai.txt
    aipref_header: false
    content_signals: false
    llms_txt_url: https://www.claix.dev/llms.txt
    x-probed: https://www.claix.dev
  train_ai:
    stance: prohibited
    text: Claix does not use Customer Content, including uploaded files, documents, prompts, payloads, schema content, questions, Outputs, database metadata, Data Maps, Routes, Retrieve requests, Retrieve query results, Guard proposals, Guard rules, or Guard decisions, to train or retrain Claix models.
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Claix
provenance_date: '2026-11-09'
provider_name: Claix
provider_slug: claix-dev
slug: claix-dev-ai-preferences
source_date: '2026-11-09'
source_filename: claix-dev-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.claix.dev/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Claix\naid: claix-dev\nurl: https://www.claix.dev/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: Claix does not use Customer Content, including uploaded files, documents, prompts, payloads, schema content,\n    questions, Outputs, database metadata, Data Maps, Routes, Retrieve requests, Retrieve query results, Guard proposals,\n    Guard rules, or Guard decisions, to train or retrain Claix models.\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: unstated\n  text:\
  \ null\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: https://www.claix.dev/ai.txt\n  llms_txt_url: https://www.claix.dev/llms.txt\n  x-probed: https://www.claix.dev\n"
source_yaml_url: https://artifacts.apis.io/claix-dev/ai-preferences/claix-dev-ai-preferences.yml
stated_fields:
- train_ai
summary_line: 1 quoted statement, read from Claix's own page on 2026-11-09.
synthetic: false
tags:
- Document Processing
- Data Extraction
- Document Intelligence
- PDF
- Excel
- OCR
- Structured Data
- AI Agents
- MCP
- A2A
- Spain
- Company
---
