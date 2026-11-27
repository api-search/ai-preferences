---
api_specs:
- filename: mireye-ask-api-openapi.yml
  format: yaml
  label: Mireye Ask API
  slug: mireye-ask-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mireye/openapi/mireye-ask-api-openapi.yml
- filename: mireye-ask-site-api-openapi.yml
  format: yaml
  label: Mireye Ask Site API
  slug: mireye-ask-site-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mireye/openapi/mireye-ask-site-api-openapi.yml
- filename: mireye-auth-api-openapi.yml
  format: yaml
  label: Mireye Auth API
  slug: mireye-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mireye/openapi/mireye-auth-api-openapi.yml
- filename: mireye-authorize-api-openapi.yml
  format: yaml
  label: Mireye Authorize API
  slug: mireye-authorize-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mireye/openapi/mireye-authorize-api-openapi.yml
- filename: mireye-feature-requests-api-openapi.yml
  format: yaml
  label: Mireye Feature Requests API
  slug: mireye-feature-requests-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mireye/openapi/mireye-feature-requests-api-openapi.yml
- filename: mireye-fetch-api-openapi.yml
  format: yaml
  label: Mireye Fetch API
  slug: mireye-fetch-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mireye/openapi/mireye-fetch-api-openapi.yml
- filename: mireye-healthz-api-openapi.yml
  format: yaml
  label: Mireye Healthz API
  slug: mireye-healthz-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mireye/openapi/mireye-healthz-api-openapi.yml
- filename: mireye-mcp-api-openapi.yml
  format: yaml
  label: Mireye Mcp API
  slug: mireye-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mireye/openapi/mireye-mcp-api-openapi.yml
- filename: mireye-meta-api-openapi.yml
  format: yaml
  label: Mireye Meta API
  slug: mireye-meta-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mireye/openapi/mireye-meta-api-openapi.yml
- filename: mireye-readyz-api-openapi.yml
  format: yaml
  label: Mireye Readyz API
  slug: mireye-readyz-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mireye/openapi/mireye-readyz-api-openapi.yml
- filename: mireye-register-api-openapi.yml
  format: yaml
  label: Mireye Register API
  slug: mireye-register-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mireye/openapi/mireye-register-api-openapi.yml
- filename: mireye-revoke-api-openapi.yml
  format: yaml
  label: Mireye Revoke API
  slug: mireye-revoke-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mireye/openapi/mireye-revoke-api-openapi.yml
- filename: mireye-sites-api-openapi.yml
  format: yaml
  label: Mireye Sites API
  slug: mireye-sites-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mireye/openapi/mireye-sites-api-openapi.yml
- filename: mireye-token-api-openapi.yml
  format: yaml
  label: Mireye Token API
  slug: mireye-token-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mireye/openapi/mireye-token-api-openapi.yml
- filename: mireye-users-api-openapi.yml
  format: yaml
  label: Mireye Users API
  slug: mireye-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mireye/openapi/mireye-users-api-openapi.yml
- filename: mireye-well-known-api-openapi.yml
  format: yaml
  label: Mireye .well Known API
  slug: mireye-well-known-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mireye/openapi/mireye-well-known-api-openapi.yml
- filename: mireye-oauth-api-openapi.yml
  format: yaml
  label: Mireye OAUTH API
  slug: mireye-oauth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mireye/openapi/mireye-oauth-api-openapi.yml
claim_count: 5
description: ''
doc:
  agent_actions:
    stance: allowed
    text: Ordinary authorized automation is permitted.
  agent_onboarding:
    stance: prohibited
    text: create multiple accounts or credentials to obtain repeated welcome allowances or avoid restrictions
  agent_purchases:
    stance: conditional
    text: Issuing or connecting a credential does not authorize a new subscription, a card charge or auto-recharge. Those require the separate funding authorization described in section 5.
  ai_use:
    stance: conditional
    text: You may use authorized inference and agent workflows only in configurations consistent with this Schedule.
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: true
    llms_txt_url: https://www.mireye.com/llms.txt
    x-probed: https://mireye.ai
  train_ai:
    stance: conditional
    text: Do not use Licensed Property Data directly or indirectly to customize, train, fine-tune or improve an AI model or product without Mireye's express written authorization within its applicable data rights.
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Mireye
provenance_date: '2026-11-10'
provider_name: Mireye
provider_slug: mireye
slug: mireye-ai-preferences
source_date: '2026-11-10'
source_filename: mireye-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.mireye.com/legal/earth/2026-10-20-v1
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Mireye\naid: mireye\nurl: https://www.mireye.com/legal/earth/2026-10-20-v1\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\n  truncated: true\ntrain_ai:\n  stance: conditional\n  text: Do not use Licensed Property Data directly or indirectly to customize, train, fine-tune or improve an AI\n    model or product without Mireye's express written authorization within its applicable data rights.\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: conditional\n  text: You may use authorized inference and agent workflows only in configurations consistent with this Schedule.\nagent_onboarding:\n  stance: prohibited\n \
  \ text: create multiple accounts or credentials to obtain repeated welcome allowances or avoid restrictions\nagent_actions:\n  stance: allowed\n  text: Ordinary authorized automation is permitted.\nagent_purchases:\n  stance: conditional\n  text: Issuing or connecting a credential does not authorize a new subscription, a card charge or auto-recharge.\n    Those require the separate funding authorization described in section 5.\nsignals:\n  aipref_header: false\n  content_signals: true\n  ai_txt_url: null\n  llms_txt_url: https://www.mireye.com/llms.txt\n  x-probed: https://mireye.ai\n"
source_yaml_url: https://artifacts.apis.io/mireye/ai-preferences/mireye-ai-preferences.yml
stated_fields:
- train_ai
- ai_use
- agent_onboarding
- agent_actions
- agent_purchases
summary_line: 5 quoted statements, read from Mireye's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Geospatial
- Geographic Information System
- Location
- AI Agents
- MCP
- Government Data
- Risk Management
- Insurance
- Data
---
