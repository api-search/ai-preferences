---
api_specs:
- filename: university-of-illinois-urbana-champaign-services-api-openapi.yml
  format: yaml
  label: Rokwire Core Building Block API
  slug: rokwire-core-building-block
  spec_type: OpenAPI
  url: https://artifacts.apis.io/university-of-illinois-urbana-champaign/openapi/university-of-illinois-urbana-champaign-services-api-openapi.yml
- filename: university-of-illinois-urbana-champaign-client-api-openapi.yml
  format: yaml
  label: Rokwire Gateway Building Block API
  slug: rokwire-gateway-building-block
  spec_type: OpenAPI
  url: https://artifacts.apis.io/university-of-illinois-urbana-champaign/openapi/university-of-illinois-urbana-champaign-client-api-openapi.yml
- filename: university-of-illinois-urbana-champaign-app-configuration-api-openapi.yml
  format: yaml
  label: University of Illinois Urbana-Champaign App Configuration API
  slug: university-of-illinois-urbana-champaign-app-configuration-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/university-of-illinois-urbana-champaign/openapi/university-of-illinois-urbana-champaign-app-configuration-api-openapi.yml
- filename: university-of-illinois-urbana-champaign-capabilities-api-openapi.yml
  format: yaml
  label: University of Illinois Urbana-Champaign Capabilities API
  slug: university-of-illinois-urbana-champaign-capabilities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/university-of-illinois-urbana-champaign/openapi/university-of-illinois-urbana-champaign-capabilities-api-openapi.yml
- filename: university-of-illinois-urbana-champaign-catalog-api-openapi.yml
  format: yaml
  label: University of Illinois Urbana-Champaign Catalog API
  slug: university-of-illinois-urbana-champaign-catalog-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/university-of-illinois-urbana-champaign/openapi/university-of-illinois-urbana-champaign-catalog-api-openapi.yml
- filename: university-of-illinois-urbana-champaign-contributions-api-openapi.yml
  format: yaml
  label: University of Illinois Urbana-Champaign Contributions API
  slug: university-of-illinois-urbana-champaign-contributions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/university-of-illinois-urbana-champaign/openapi/university-of-illinois-urbana-champaign-contributions-api-openapi.yml
- filename: university-of-illinois-urbana-champaign-schedule-api-openapi.yml
  format: yaml
  label: University of Illinois Urbana-Champaign Schedule API
  slug: university-of-illinois-urbana-champaign-schedule-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/university-of-illinois-urbana-champaign/openapi/university-of-illinois-urbana-champaign-schedule-api-openapi.yml
- filename: university-of-illinois-urbana-champaign-talents-api-openapi.yml
  format: yaml
  label: University of Illinois Urbana-Champaign Talents API
  slug: university-of-illinois-urbana-champaign-talents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/university-of-illinois-urbana-champaign/openapi/university-of-illinois-urbana-champaign-talents-api-openapi.yml
- filename: university-of-illinois-urbana-champaign-admin-api-openapi.yml
  format: yaml
  label: University of Illinois Urbana-Champaign Admin API
  slug: university-of-illinois-urbana-champaign-admin-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/university-of-illinois-urbana-champaign/openapi/university-of-illinois-urbana-champaign-admin-api-openapi.yml
- filename: university-of-illinois-urbana-champaign-bbs-api-openapi.yml
  format: yaml
  label: University of Illinois Urbana-Champaign BBs API
  slug: university-of-illinois-urbana-champaign-bbs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/university-of-illinois-urbana-champaign/openapi/university-of-illinois-urbana-champaign-bbs-api-openapi.yml
- filename: university-of-illinois-urbana-champaign-system-api-openapi.yml
  format: yaml
  label: University of Illinois Urbana-Champaign System API
  slug: university-of-illinois-urbana-champaign-system-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/university-of-illinois-urbana-champaign/openapi/university-of-illinois-urbana-champaign-system-api-openapi.yml
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: Do not, unless expressly permitted in the applicable documentation contained in or accompanying the Services or otherwise authorized by University in writing, make any programmatic access to the Services, e.g. via application programming interface (API), except for the purpose of making authorized back-up copies.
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
    x-probed: https://illinois.edu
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
name: University of Illinois Urbana-Champaign
provenance_date: '2026-11-10'
provider_name: University of Illinois Urbana-Champaign
provider_slug: university-of-illinois-urbana-champaign
slug: university-of-illinois-urbana-champaign-ai-preferences
source_date: '2026-11-10'
source_filename: university-of-illinois-urbana-champaign-ai-preferences.yml
source_heading: AI Preferences
source_page: https://publish.illinois.edu/experts-help/terms-of-use/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: University of Illinois Urbana-Champaign\naid: university-of-illinois-urbana-champaign\nurl: https://publish.illinois.edu/experts-help/terms-of-use/\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: Do not, unless expressly permitted in the applicable documentation contained in or accompanying the Services\n    or otherwise authorized by University in writing, make any programmatic access to the Services,\
  \ e.g. via application\n    programming interface (API), except for the purpose of making authorized back-up copies.\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://illinois.edu\n"
source_yaml_url: https://artifacts.apis.io/university-of-illinois-urbana-champaign/ai-preferences/university-of-illinois-urbana-champaign-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from University of Illinois Urbana-Champaign's own page on 2026-11-10.
synthetic: false
tags:
- University
- Higher Education
- Education
- Public Research University
- United States
- Illinois
- Big Ten
- Land-Grant University
- Course Catalog
- Research Data
- Research Repository
- Open Data
- Identity Federation
- OAI-PMH
- Library
- Research Computing
- Open Source
---
