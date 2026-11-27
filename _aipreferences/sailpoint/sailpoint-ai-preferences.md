---
api_specs:
- filename: sailpoint-access-profiles-api-openapi.yml
  format: yaml
  label: SailPoint Access Profiles API
  slug: sailpoint-access-profiles-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sailpoint/openapi/sailpoint-access-profiles-api-openapi.yml
- filename: sailpoint-certifications-api-openapi.yml
  format: yaml
  label: SailPoint Certifications API
  slug: sailpoint-certifications-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sailpoint/openapi/sailpoint-certifications-api-openapi.yml
- filename: sailpoint-identities-api-openapi.yml
  format: yaml
  label: SailPoint Identities API
  slug: sailpoint-identities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sailpoint/openapi/sailpoint-identities-api-openapi.yml
- filename: sailpoint-roles-api-openapi.yml
  format: yaml
  label: SailPoint Roles API
  slug: sailpoint-roles-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sailpoint/openapi/sailpoint-roles-api-openapi.yml
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: using or attempting to use spiders, robots, avatars, intelligent agents, or any other extraction, navigation, or search tools, except for a normal browser as used by a natural person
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
    x-probed: https://www.sailpoint.com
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
name: SailPoint
provenance_date: '2026-11-10'
provider_name: SailPoint
provider_slug: sailpoint
slug: sailpoint-ai-preferences
source_date: '2026-11-10'
source_filename: sailpoint-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.sailpoint.com/legal/terms-of-use
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: SailPoint\naid: sailpoint\nurl: https://www.sailpoint.com/legal/terms-of-use\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: using or attempting to use spiders, robots, avatars, intelligent agents, or any other extraction, navigation,\n    or search tools, except for a normal browser as used by a natural person\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n\
  \  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://www.sailpoint.com\n"
source_yaml_url: https://artifacts.apis.io/sailpoint/ai-preferences/sailpoint-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from SailPoint's own page on 2026-11-10.
synthetic: false
tags:
- Access Governance
- Compliance
- Identity and Access Management
- Identity Security
- Security
---
