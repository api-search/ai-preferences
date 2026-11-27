---
api_specs:
- filename: active-directory-app-role-assignments-api-openapi.yml
  format: yaml
  label: Microsoft Active Directory App Role Assignments API
  slug: active-directory-app-role-assignments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/active-directory/openapi/active-directory-app-role-assignments-api-openapi.yml
- filename: active-directory-applications-api-openapi.yml
  format: yaml
  label: Microsoft Active Directory Applications API
  slug: active-directory-applications-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/active-directory/openapi/active-directory-applications-api-openapi.yml
- filename: active-directory-members-api-openapi.yml
  format: yaml
  label: Microsoft Active Directory Members API
  slug: active-directory-members-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/active-directory/openapi/active-directory-members-api-openapi.yml
- filename: active-directory-owners-api-openapi.yml
  format: yaml
  label: Microsoft Active Directory Owners API
  slug: active-directory-owners-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/active-directory/openapi/active-directory-owners-api-openapi.yml
- filename: active-directory-service-principals-api-openapi.yml
  format: yaml
  label: Microsoft Active Directory Service Principals API
  slug: active-directory-service-principals-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/active-directory/openapi/active-directory-service-principals-api-openapi.yml
- filename: active-directory-users-api-openapi.yml
  format: yaml
  label: Microsoft Active Directory Users API
  slug: active-directory-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/active-directory/openapi/active-directory-users-api-openapi.yml
- filename: active-directory-directory-roles-api-openapi.yml
  format: yaml
  label: Microsoft Active Directory Roles API
  slug: microsoft-active-directory-directory-roles-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/active-directory/openapi/active-directory-directory-roles-api-openapi.yml
- filename: active-directory-groups-api-openapi.yml
  format: yaml
  label: Microsoft Active Directory Groups API
  slug: active-directory-groups-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/active-directory/openapi/active-directory-groups-api-openapi.yml
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: conditional
    text: Scrape, build databases or otherwise create copies of any data accessed or obtained using the Microsoft APIs, except as necessary to enable an intended usage scenario for your Application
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
    x-probed: https://www.microsoft.com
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
name: Microsoft Active Directory
provenance_date: '2026-11-09'
provider_name: Microsoft Active Directory
provider_slug: active-directory
slug: active-directory-ai-preferences
source_date: '2026-11-09'
source_filename: active-directory-ai-preferences.yml
source_heading: AI Preferences
source_page: https://learn.microsoft.com/en-us/legal/microsoft-apis/terms-of-use
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Microsoft Active Directory\naid: active-directory\nurl: https://learn.microsoft.com/en-us/legal/microsoft-apis/terms-of-use\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: conditional\n  text: Scrape, build databases or otherwise create copies of any data accessed or obtained using the Microsoft\n    APIs, except as necessary to enable an intended usage scenario for your Application\nagent_purchases:\n  stance: unstated\n\
  \  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://www.microsoft.com\n"
source_yaml_url: https://artifacts.apis.io/active-directory/ai-preferences/active-directory-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from Microsoft Active Directory's own page on 2026-11-09.
synthetic: false
tags:
- Active Directory
- Authentication
- Authorization
- Directory Services
- Identity and Access Management
- Microsoft Entra
- Zero Trust
---
