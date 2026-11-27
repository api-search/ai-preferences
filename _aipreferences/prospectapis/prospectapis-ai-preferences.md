---
api_specs:
- filename: prospectapis-pricing-api-openapi.yml
  format: yaml
  label: ProspectAPIs Pricing API
  slug: prospectapis-pricing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/prospectapis/openapi/prospectapis-pricing-api-openapi.yml
- filename: prospectapis-watchlists-api-openapi.yml
  format: yaml
  label: ProspectAPIs Watchlists API
  slug: prospectapis-watchlists-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/prospectapis/openapi/prospectapis-watchlists-api-openapi.yml
- filename: prospectapis-account-api-openapi.yml
  format: yaml
  label: ProspectAPIs Account API
  slug: prospectapis-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/prospectapis/openapi/prospectapis-account-api-openapi.yml
- filename: prospectapis-account-insights-api-openapi.yml
  format: yaml
  label: ProspectAPIs Account insights API
  slug: prospectapis-account-insights-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/prospectapis/openapi/prospectapis-account-insights-api-openapi.yml
- filename: prospectapis-ads-api-openapi.yml
  format: yaml
  label: ProspectAPIs Ads API
  slug: prospectapis-ads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/prospectapis/openapi/prospectapis-ads-api-openapi.yml
- filename: prospectapis-companies-api-openapi.yml
  format: yaml
  label: ProspectAPIs Companies API
  slug: prospectapis-companies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/prospectapis/openapi/prospectapis-companies-api-openapi.yml
- filename: prospectapis-connected-account-api-openapi.yml
  format: yaml
  label: ProspectAPIs Connected account API
  slug: prospectapis-connected-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/prospectapis/openapi/prospectapis-connected-account-api-openapi.yml
- filename: prospectapis-email-verification-api-openapi.yml
  format: yaml
  label: ProspectAPIs Email verification API
  slug: prospectapis-email-verification-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/prospectapis/openapi/prospectapis-email-verification-api-openapi.yml
- filename: prospectapis-events-api-openapi.yml
  format: yaml
  label: ProspectAPIs Events API
  slug: prospectapis-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/prospectapis/openapi/prospectapis-events-api-openapi.yml
- filename: prospectapis-funding-api-openapi.yml
  format: yaml
  label: ProspectAPIs Funding API
  slug: prospectapis-funding-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/prospectapis/openapi/prospectapis-funding-api-openapi.yml
- filename: prospectapis-health-api-openapi.yml
  format: yaml
  label: ProspectAPIs Health API
  slug: prospectapis-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/prospectapis/openapi/prospectapis-health-api-openapi.yml
- filename: prospectapis-launches-api-openapi.yml
  format: yaml
  label: ProspectAPIs Launches API
  slug: prospectapis-launches-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/prospectapis/openapi/prospectapis-launches-api-openapi.yml
- filename: prospectapis-messaging-reads-api-openapi.yml
  format: yaml
  label: ProspectAPIs Messaging reads API
  slug: prospectapis-messaging-reads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/prospectapis/openapi/prospectapis-messaging-reads-api-openapi.yml
- filename: prospectapis-meta-api-openapi.yml
  format: yaml
  label: ProspectAPIs Meta API
  slug: prospectapis-meta-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/prospectapis/openapi/prospectapis-meta-api-openapi.yml
- filename: prospectapis-people-reads-api-openapi.yml
  format: yaml
  label: ProspectAPIs People reads API
  slug: prospectapis-people-reads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/prospectapis/openapi/prospectapis-people-reads-api-openapi.yml
- filename: prospectapis-people-writes-api-openapi.yml
  format: yaml
  label: ProspectAPIs People writes API
  slug: prospectapis-people-writes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/prospectapis/openapi/prospectapis-people-writes-api-openapi.yml
- filename: prospectapis-prospectapis-api-api-openapi.yml
  format: yaml
  label: ProspectAPIs ProspectAPIs API
  slug: prospectapis-prospectapis-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/prospectapis/openapi/prospectapis-prospectapis-api-api-openapi.yml
- filename: prospectapis-research-api-openapi.yml
  format: yaml
  label: ProspectAPIs Research API
  slug: prospectapis-research-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/prospectapis/openapi/prospectapis-research-api-openapi.yml
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: conditional
    text: Some endpoints act on a third-party professional network account that you connect to the service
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
    llms_txt_url: https://prospectapis.com/llms.txt
    x-probed: https://prospectapis.com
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
name: ProspectAPIs
provenance_date: '2026-11-10'
provider_name: ProspectAPIs
provider_slug: prospectapis
slug: prospectapis-ai-preferences
source_date: '2026-11-10'
source_filename: prospectapis-ai-preferences.yml
source_heading: AI Preferences
source_page: https://prospectapis.com/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: ProspectAPIs\naid: prospectapis\nurl: https://prospectapis.com/terms\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: conditional\n  text: Some endpoints act on a third-party professional network account that you connect to the service\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: true\n  ai_txt_url: null\n  llms_txt_url: https://prospectapis.com/llms.txt\n\
  \  x-probed: https://prospectapis.com\n"
source_yaml_url: https://artifacts.apis.io/prospectapis/ai-preferences/prospectapis-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from ProspectAPIs's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Funding
- Research
- Data
- Funding Data
- Prospect Research
- Email Verification
- LinkedIn data
- Watchlist
- MCP
---
