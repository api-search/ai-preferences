---
api_specs:
- filename: permutive-contextual-api-openapi.yml
  format: yaml
  label: Permutive Contextual API
  slug: permutive-contextual-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/permutive/openapi/permutive-contextual-api-openapi.yml
- filename: permutive-cohorts-api-openapi.yml
  format: yaml
  label: Permutive Cohorts API
  slug: permutive-cohorts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/permutive/openapi/permutive-cohorts-api-openapi.yml
- filename: permutive-events-api-openapi.yml
  format: yaml
  label: Permutive Events API
  slug: permutive-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/permutive/openapi/permutive-events-api-openapi.yml
- filename: permutive-identity-api-openapi.yml
  format: yaml
  label: Permutive Identity API
  slug: permutive-identity-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/permutive/openapi/permutive-identity-api-openapi.yml
- filename: permutive-segmentation-api-openapi.yml
  format: yaml
  label: Permutive Segmentation API
  slug: permutive-segmentation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/permutive/openapi/permutive-segmentation-api-openapi.yml
- filename: permutive-taxonomy-api-openapi.yml
  format: yaml
  label: Permutive Taxonomy API
  slug: permutive-taxonomy-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/permutive/openapi/permutive-taxonomy-api-openapi.yml
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: Any "robot", "bot", "spider", "scraper" or other automated device, program, tool, algorithm, code, process or methodology to access, obtain, copy, monitor or republish any portion of our site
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
    x-probed: https://permutive.com
  train_ai:
    stance: prohibited
    text: You shall not conduct, facilitate, authorise or permit any text or data mining or web scraping in relation to our Site or any services provided via, or in relation to, our Site for any purpose, including the development, training, fine-tuning or validation of AI systems or models.
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Permutive
provenance_date: '2026-11-10'
provider_name: Permutive
provider_slug: permutive
slug: permutive-ai-preferences
source_date: '2026-11-10'
source_filename: permutive-ai-preferences.yml
source_heading: AI Preferences
source_page: https://permutive.com/terms-of-service
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Permutive\naid: permutive\nurl: https://permutive.com/terms-of-service\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: You shall not conduct, facilitate, authorise or permit any text or data mining or web scraping in relation\n    to our Site or any services provided via, or in relation to, our Site for any purpose, including the development,\n    training, fine-tuning or validation of AI systems or models.\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n\
  \  text: Any \"robot\", \"bot\", \"spider\", \"scraper\" or other automated device, program, tool, algorithm, code, process\n    or methodology to access, obtain, copy, monitor or republish any portion of our site\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://permutive.com\n"
source_yaml_url: https://artifacts.apis.io/permutive/ai-preferences/permutive-ai-preferences.yml
stated_fields:
- train_ai
- agent_actions
summary_line: 2 quoted statements, read from Permutive's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Publishing
- Advertising
- AdTech
- MarTech
- Audiences
- Data Collaboration
- Data Management Platform
- Contextual
- Identity
- Segmentation
- Agents
- A2A
---
