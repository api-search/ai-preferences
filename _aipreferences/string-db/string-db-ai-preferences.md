---
api_specs:
- filename: string-db-annotation-api-openapi.yml
  format: yaml
  label: STRING Annotation API
  slug: string-db-annotation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/string-db/openapi/string-db-annotation-api-openapi.yml
- filename: string-db-enrichment-api-openapi.yml
  format: yaml
  label: STRING Enrichment API
  slug: string-db-enrichment-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/string-db/openapi/string-db-enrichment-api-openapi.yml
- filename: string-db-homology-api-openapi.yml
  format: yaml
  label: STRING Homology API
  slug: string-db-homology-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/string-db/openapi/string-db-homology-api-openapi.yml
- filename: string-db-identifiers-api-openapi.yml
  format: yaml
  label: STRING Identifiers API
  slug: string-db-identifiers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/string-db/openapi/string-db-identifiers-api-openapi.yml
- filename: string-db-network-api-openapi.yml
  format: yaml
  label: STRING Network API
  slug: string-db-network-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/string-db/openapi/string-db-network-api-openapi.yml
- filename: string-db-utility-api-openapi.yml
  format: yaml
  label: STRING Utility API
  slug: string-db-utility-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/string-db/openapi/string-db-utility-api-openapi.yml
- filename: string-db-valuesranks-api-openapi.yml
  format: yaml
  label: STRING Valuesranks API
  slug: string-db-valuesranks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/string-db/openapi/string-db-valuesranks-api-openapi.yml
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
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: null
    x-probed: https://www.string-db.org
  train_ai:
    stance: prohibited
    text: Chat messages are not used for training language models.
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: STRING
provenance_date: '2026-11-10'
provider_name: STRING
provider_slug: string-db
slug: string-db-ai-preferences
source_date: '2026-11-10'
source_filename: string-db-ai-preferences.yml
source_heading: AI Preferences
source_page: https://string-db.org/cgi/info?footer_active_subpage=cookies
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: STRING\naid: string-db\nurl: https://string-db.org/cgi/info?footer_active_subpage=cookies\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: Chat messages are not used for training language models.\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: unstated\n  text: null\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://www.string-db.org\n"
source_yaml_url: https://artifacts.apis.io/string-db/ai-preferences/string-db-ai-preferences.yml
stated_fields:
- train_ai
summary_line: 1 quoted statement, read from STRING's own page on 2026-11-10.
synthetic: false
tags:
- Bioinformatics
- Proteins
- Genomics
- Life Sciences
- Research
- Open Data
---
