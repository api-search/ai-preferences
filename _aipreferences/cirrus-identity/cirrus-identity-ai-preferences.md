---
api_specs:
- filename: cirrus-identity-endpoints-api-openapi.yml
  format: yaml
  label: Cirrus Identity Endpoints API
  slug: cirrus-identity-endpoints-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cirrus-identity/openapi/cirrus-identity-endpoints-api-openapi.yml
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: access, attempt to access, or use the Site (in full or in part) through any automated means, including but not limited to the use of scripts, web crawlers, or other forms of automation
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
    llms_txt_url: https://www.cirrusidentity.com/llms.txt
    x-probed: https://cirrusidentity.com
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
name: Cirrus Identity
provenance_date: '2026-11-09'
provider_name: Cirrus Identity
provider_slug: cirrus-identity
slug: cirrus-identity-ai-preferences
source_date: '2026-11-09'
source_filename: cirrus-identity-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.cirrusidentity.com/terms-of-service
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Cirrus Identity\naid: cirrus-identity\nurl: https://www.cirrusidentity.com/terms-of-service\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: access, attempt to access, or use the Site (in full or in part) through any automated means, including but\n    not limited to the use of scripts, web crawlers, or other forms of automation\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header:\
  \ false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://www.cirrusidentity.com/llms.txt\n  x-probed: https://cirrusidentity.com\n"
source_yaml_url: https://artifacts.apis.io/cirrus-identity/ai-preferences/cirrus-identity-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from Cirrus Identity's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Identity
- Authentication
- SSO
- SAML
- OpenID Connect
- Higher Education
- Identity and Access Management
- Federation
- Logs
- Identity Federation
---
