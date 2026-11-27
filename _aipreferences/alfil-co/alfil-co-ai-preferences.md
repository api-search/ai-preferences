---
api_specs:
- filename: alfil-co-b-squeda-api-openapi.yml
  format: yaml
  label: Alfil Búsqueda API
  slug: alfil-co-b-squeda-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/alfil-co/openapi/alfil-co-b-squeda-api-openapi.yml
- filename: alfil-co-congreso-api-openapi.yml
  format: yaml
  label: Alfil Congreso API
  slug: alfil-co-congreso-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/alfil-co/openapi/alfil-co-congreso-api-openapi.yml
- filename: alfil-co-contrataci-n-api-openapi.yml
  format: yaml
  label: Alfil Contratación API
  slug: alfil-co-contrataci-n-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/alfil-co/openapi/alfil-co-contrataci-n-api-openapi.yml
- filename: alfil-co-electoral-api-openapi.yml
  format: yaml
  label: Alfil Electoral API
  slug: alfil-co-electoral-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/alfil-co/openapi/alfil-co-electoral-api-openapi.yml
- filename: alfil-co-finanzas-api-openapi.yml
  format: yaml
  label: Alfil Finanzas API
  slug: alfil-co-finanzas-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/alfil-co/openapi/alfil-co-finanzas-api-openapi.yml
- filename: alfil-co-geograf-as-api-openapi.yml
  format: yaml
  label: Alfil Geografías API
  slug: alfil-co-geograf-as-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/alfil-co/openapi/alfil-co-geograf-as-api-openapi.yml
- filename: alfil-co-partidos-api-openapi.yml
  format: yaml
  label: Alfil Partidos API
  slug: alfil-co-partidos-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/alfil-co/openapi/alfil-co-partidos-api-openapi.yml
- filename: alfil-co-pol-ticos-api-openapi.yml
  format: yaml
  label: Alfil Políticos API
  slug: alfil-co-pol-ticos-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/alfil-co/openapi/alfil-co-pol-ticos-api-openapi.yml
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: conditional
    text: extraer sistemática o masivamente, hacer scraping, usar bots, exceder cuotas, evadir rate limits o replicar el servicio sin una API o licencia escrita que lo permita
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
    llms_txt_url: https://www.alfil.co/llms.txt
    x-probed: https://alfil.co
  train_ai:
    stance: conditional
    text: entrenar modelos con contenido de Alfil sin permiso escrito
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Alfil
provenance_date: '2026-11-09'
provider_name: Alfil
provider_slug: alfil-co
slug: alfil-co-ai-preferences
source_date: '2026-11-09'
source_filename: alfil-co-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.alfil.co/tos
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Alfil\naid: alfil-co\nurl: https://www.alfil.co/tos\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: conditional\n  text: entrenar modelos con contenido de Alfil sin permiso escrito\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: conditional\n  text: extraer sistemática o masivamente, hacer scraping, usar bots, exceder cuotas, evadir rate limits o replicar\n    el servicio sin una API o licencia escrita que lo permita\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header:\
  \ false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://www.alfil.co/llms.txt\n  x-probed: https://alfil.co\n"
source_yaml_url: https://artifacts.apis.io/alfil-co/ai-preferences/alfil-co-ai-preferences.yml
stated_fields:
- train_ai
- agent_actions
summary_line: 2 quoted statements, read from Alfil's own page on 2026-11-09.
synthetic: false
tags:
- Politics
- Colombia
- Elections
- Public Procurement
- Data Analysis
- Intelligence
---
