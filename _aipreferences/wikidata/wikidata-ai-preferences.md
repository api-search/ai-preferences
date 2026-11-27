---
api_specs:
- filename: wikidata-descriptions-api-openapi.yml
  format: yaml
  label: Wikidata Descriptions API
  slug: wikidata-descriptions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wikidata/openapi/wikidata-descriptions-api-openapi.yml
- filename: wikidata-items-api-openapi.yml
  format: yaml
  label: Wikidata Items API
  slug: wikidata-items-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wikidata/openapi/wikidata-items-api-openapi.yml
- filename: wikidata-labels-api-openapi.yml
  format: yaml
  label: Wikidata Labels API
  slug: wikidata-labels-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wikidata/openapi/wikidata-labels-api-openapi.yml
- filename: wikidata-properties-api-openapi.yml
  format: yaml
  label: Wikidata Properties API
  slug: wikidata-properties-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wikidata/openapi/wikidata-properties-api-openapi.yml
- filename: wikidata-statements-api-openapi.yml
  format: yaml
  label: Wikidata Statements API
  slug: wikidata-statements-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wikidata/openapi/wikidata-statements-api-openapi.yml
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: conditional
    text: Engaging in automated uses of the Project Websites that are abusive or disruptive of the services, violate acceptable usage policies where available, or have not been approved by the Wikimedia community;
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
    llms_txt_url: null
    x-probed: https://www.wikidata.org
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
name: Wikidata
provenance_date: '2026-11-10'
provider_name: Wikidata
provider_slug: wikidata
slug: wikidata-ai-preferences
source_date: '2026-11-10'
source_filename: wikidata-ai-preferences.yml
source_heading: AI Preferences
source_page: https://foundation.wikimedia.org/wiki/Terms_of_Use
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Wikidata\naid: wikidata\nurl: https://foundation.wikimedia.org/wiki/Terms_of_Use\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: conditional\n  text: Engaging in automated uses of the Project Websites that are abusive or disruptive of the services, violate\n    acceptable usage policies where available, or have not been approved by the Wikimedia community;\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n\
  \  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://www.wikidata.org\n"
source_yaml_url: https://artifacts.apis.io/wikidata/ai-preferences/wikidata-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from Wikidata's own page on 2026-11-10.
synthetic: false
tags:
- Knowledge Graph
- Linked Data
- Open Data
- Semantic Web
- SPARQL
- Wikipedia
---
