---
api_specs:
- filename: openlaws-courts-api-openapi.yml
  format: yaml
  label: OpenLaws Courts API
  slug: openlaws-courts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/openlaws/openapi/openlaws-courts-api-openapi.yml
- filename: openlaws-jurisdictions-api-openapi.yml
  format: yaml
  label: OpenLaws Jurisdictions API
  slug: openlaws-jurisdictions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/openlaws/openapi/openlaws-jurisdictions-api-openapi.yml
- filename: openlaws-law-divisions-api-openapi.yml
  format: yaml
  label: OpenLaws Law Divisions API
  slug: openlaws-law-divisions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/openlaws/openapi/openlaws-law-divisions-api-openapi.yml
- filename: openlaws-laws-api-openapi.yml
  format: yaml
  label: OpenLaws Laws API
  slug: openlaws-laws-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/openlaws/openapi/openlaws-laws-api-openapi.yml
- filename: openlaws-opinions-api-openapi.yml
  format: yaml
  label: OpenLaws Opinions API
  slug: openlaws-opinions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/openlaws/openapi/openlaws-opinions-api-openapi.yml
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: access or use the Services or Content via mechanical, programmatic, robotic, scripted or other automated means, or by any means other than the interface provided with the Services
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
    content_signals: true
    llms_txt_url: null
    x-probed: https://openlaws.us
  train_ai:
    stance: prohibited
    text: use, or allow third parties to use, the Services, or any Content, data, output, or other information received or derived from the Services, to directly or indirectly create, train, test, or otherwise improve any machine learning algorithm or artificial intelligence system that mimics or performs any function substantially similar to any function contained in the Services
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: OpenLaws
provenance_date: '2026-11-10'
provider_name: OpenLaws
provider_slug: openlaws
slug: openlaws-ai-preferences
source_date: '2026-11-10'
source_filename: openlaws-ai-preferences.yml
source_heading: AI Preferences
source_page: https://openlaws.us/terms/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: OpenLaws\naid: openlaws\nurl: https://openlaws.us/terms/\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: use, or allow third parties to use, the Services, or any Content, data, output, or other information received\n    or derived from the Services, to directly or indirectly create, train, test, or otherwise improve any machine\n    learning algorithm or artificial intelligence system that mimics or performs any function substantially similar\n    to any function contained in the Services\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n\
  \  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: access or use the Services or Content via mechanical, programmatic, robotic, scripted or other automated\n    means, or by any means other than the interface provided with the Services\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: true\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://openlaws.us\n"
source_yaml_url: https://artifacts.apis.io/openlaws/ai-preferences/openlaws-ai-preferences.yml
stated_fields:
- train_ai
- agent_actions
summary_line: 2 quoted statements, read from OpenLaws's own page on 2026-11-10.
synthetic: false
tags:
- Legal
- Law
- Statutes
- Regulations
- Constitutions
- Case Law
- Citations
- Search
- RAG
- Legal Tech
- RegTech
- Compliance
- GRC
- Government Data
---
