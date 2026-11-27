---
api_specs:
- filename: aweber-accounts-api-openapi.yml
  format: yaml
  label: AWeber Accounts API
  slug: aweber-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aweber/openapi/aweber-accounts-api-openapi.yml
- filename: aweber-broadcasts-api-openapi.yml
  format: yaml
  label: AWeber Broadcasts API
  slug: aweber-broadcasts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aweber/openapi/aweber-broadcasts-api-openapi.yml
- filename: aweber-campaigns-api-openapi.yml
  format: yaml
  label: AWeber Campaigns API
  slug: aweber-campaigns-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aweber/openapi/aweber-campaigns-api-openapi.yml
- filename: aweber-custom-fields-api-openapi.yml
  format: yaml
  label: AWeber Custom Fields API
  slug: aweber-custom-fields-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aweber/openapi/aweber-custom-fields-api-openapi.yml
- filename: aweber-landing-pages-api-openapi.yml
  format: yaml
  label: AWeber Landing Pages API
  slug: aweber-landing-pages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aweber/openapi/aweber-landing-pages-api-openapi.yml
- filename: aweber-lists-api-openapi.yml
  format: yaml
  label: AWeber Lists API
  slug: aweber-lists-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aweber/openapi/aweber-lists-api-openapi.yml
- filename: aweber-segments-api-openapi.yml
  format: yaml
  label: AWeber Segments API
  slug: aweber-segments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aweber/openapi/aweber-segments-api-openapi.yml
- filename: aweber-subscribers-api-openapi.yml
  format: yaml
  label: AWeber Subscribers API
  slug: aweber-subscribers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aweber/openapi/aweber-subscribers-api-openapi.yml
- filename: aweber-integrations-api-openapi.yml
  format: yaml
  label: AWeber Integrations API
  slug: aweber-integrations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aweber/openapi/aweber-integrations-api-openapi.yml
- filename: aweber-beta-endpoints-api-openapi.yml
  format: yaml
  label: AWeber Beta Endpoints API
  slug: aweber-beta-endpoints-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aweber/openapi/aweber-beta-endpoints-api-openapi.yml
- filename: aweber-oauth-1-0a-reference-api-openapi.yml
  format: yaml
  label: AWeber OAuth 1.0a Reference API
  slug: aweber-oauth-1-0a-reference-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aweber/openapi/aweber-oauth-1-0a-reference-api-openapi.yml
- filename: aweber-oauth-2-0-reference-api-openapi.yml
  format: yaml
  label: AWeber OAuth 2.0 Reference API
  slug: aweber-oauth-2-0-reference-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aweber/openapi/aweber-oauth-2-0-reference-api-openapi.yml
- filename: aweber-webforms-api-openapi.yml
  format: yaml
  label: AWeber Webforms API
  slug: aweber-webforms-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aweber/openapi/aweber-webforms-api-openapi.yml
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: Batching or in any way trying to script the addition of new subscribers to the web form subscribe methods is strictly forbidden.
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
    llms_txt_url: https://www.aweber.com/llms.txt
    x-probed: https://www.aweber.com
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
name: AWeber
provenance_date: '2026-11-09'
provider_name: AWeber
provider_slug: aweber
slug: aweber-ai-preferences
source_date: '2026-11-09'
source_filename: aweber-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.aweber.com/service-agreement.htm
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: AWeber\naid: aweber\nurl: https://www.aweber.com/service-agreement.htm\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\n  sources:\n  - https://www.aweber.com/antispam.htm\n  - https://www.aweber.com/service-agreement.htm\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: Batching or in any way trying to script the addition of new subscribers to the web form subscribe methods\n    is strictly forbidden.\nagent_purchases:\n  stance: unstated\n  text:\
  \ null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://www.aweber.com/llms.txt\n  x-probed: https://www.aweber.com\n"
source_yaml_url: https://artifacts.apis.io/aweber/ai-preferences/aweber-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from AWeber's own page on 2026-11-09.
synthetic: false
tags:
- Email Marketing
- Marketing Automation
- Email
- Newsletters
- Subscribers
- Campaigns
- Landing Pages
- Web Forms
- Segments
- Webhook
- OAuth
- Small Business
- Authentication
---
