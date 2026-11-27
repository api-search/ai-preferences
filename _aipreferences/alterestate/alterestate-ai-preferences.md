---
api_specs:
- filename: alterestate-agents-api-openapi.yml
  format: yaml
  label: AlterEstate Agents API
  slug: alterestate-agents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/alterestate/openapi/alterestate-agents-api-openapi.yml
- filename: alterestate-developments-api-openapi.yml
  format: yaml
  label: AlterEstate Developments API
  slug: alterestate-developments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/alterestate/openapi/alterestate-developments-api-openapi.yml
- filename: alterestate-leads-api-openapi.yml
  format: yaml
  label: AlterEstate Leads API
  slug: alterestate-leads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/alterestate/openapi/alterestate-leads-api-openapi.yml
- filename: alterestate-locations-api-openapi.yml
  format: yaml
  label: AlterEstate Locations API
  slug: alterestate-locations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/alterestate/openapi/alterestate-locations-api-openapi.yml
- filename: alterestate-properties-api-openapi.yml
  format: yaml
  label: AlterEstate Properties API
  slug: alterestate-properties-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/alterestate/openapi/alterestate-properties-api-openapi.yml
claim_count: 3
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: Utilizar agentes, asistentes o modelos de inteligencia artificial
  agent_onboarding:
    stance: conditional
    text: Crear cuentas, utilizar cuentas de terceros, compartir credenciales o aprovechar períodos de prueba con el propósito de extraer información de la plataforma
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
    llms_txt_url: https://alterestate.com/llms.txt
    x-probed: https://alterestate.com
  train_ai:
    stance: prohibited
    text: o para el entrenamiento, ajuste o alimentación de modelos de inteligencia artificial
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: AlterEstate
provenance_date: '2026-11-09'
provider_name: AlterEstate
provider_slug: alterestate
slug: alterestate-ai-preferences
source_date: '2026-11-09'
source_filename: alterestate-ai-preferences.yml
source_heading: AI Preferences
source_page: https://alterestate.com/do/terminos-condiciones
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: AlterEstate\naid: alterestate\nurl: https://alterestate.com/do/terminos-condiciones\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: o para el entrenamiento, ajuste o alimentación de modelos de inteligencia artificial\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: conditional\n  text: Crear cuentas, utilizar cuentas de terceros, compartir credenciales o aprovechar períodos de prueba con\n    el propósito de extraer información de la plataforma\nagent_actions:\n  stance: prohibited\n  text: Utilizar agentes, asistentes\
  \ o modelos de inteligencia artificial\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://alterestate.com/llms.txt\n  x-probed: https://alterestate.com\n"
source_yaml_url: https://artifacts.apis.io/alterestate/ai-preferences/alterestate-ai-preferences.yml
stated_fields:
- train_ai
- agent_onboarding
- agent_actions
summary_line: 3 quoted statements, read from AlterEstate's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Real Estate
- CRM
- Property Management
- Lead Management
- Latin America
- Software-as-a-Service
- Artificial Intelligence
- MCP
---
