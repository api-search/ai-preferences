---
api_specs:
- filename: propraven-com-account-api-openapi.yml
  format: yaml
  label: propraven-com Account API
  slug: propraven-com-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/propraven-com/openapi/propraven-com-account-api-openapi.yml
- filename: propraven-com-coverage-api-openapi.yml
  format: yaml
  label: propraven-com Coverage API
  slug: propraven-com-coverage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/propraven-com/openapi/propraven-com-coverage-api-openapi.yml
- filename: propraven-com-credits-api-openapi.yml
  format: yaml
  label: propraven-com Credits API
  slug: propraven-com-credits-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/propraven-com/openapi/propraven-com-credits-api-openapi.yml
- filename: propraven-com-deals-api-openapi.yml
  format: yaml
  label: propraven-com Deals API
  slug: propraven-com-deals-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/propraven-com/openapi/propraven-com-deals-api-openapi.yml
- filename: propraven-com-distribution-api-openapi.yml
  format: yaml
  label: propraven-com Distribution API
  slug: propraven-com-distribution-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/propraven-com/openapi/propraven-com-distribution-api-openapi.yml
- filename: propraven-com-leads-api-openapi.yml
  format: yaml
  label: propraven-com Leads API
  slug: propraven-com-leads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/propraven-com/openapi/propraven-com-leads-api-openapi.yml
- filename: propraven-com-market-api-openapi.yml
  format: yaml
  label: propraven-com Market API
  slug: propraven-com-market-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/propraven-com/openapi/propraven-com-market-api-openapi.yml
- filename: propraven-com-owners-api-openapi.yml
  format: yaml
  label: propraven-com Owners API
  slug: propraven-com-owners-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/propraven-com/openapi/propraven-com-owners-api-openapi.yml
- filename: propraven-com-parcels-api-openapi.yml
  format: yaml
  label: propraven-com Parcels API
  slug: propraven-com-parcels-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/propraven-com/openapi/propraven-com-parcels-api-openapi.yml
- filename: propraven-com-property-intelligence-api-openapi.yml
  format: yaml
  label: propraven-com Property Intelligence API
  slug: propraven-com-property-intelligence-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/propraven-com/openapi/propraven-com-property-intelligence-api-openapi.yml
- filename: propraven-com-search-api-openapi.yml
  format: yaml
  label: propraven-com Search API
  slug: propraven-com-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/propraven-com/openapi/propraven-com-search-api-openapi.yml
- filename: propraven-com-storefront-api-openapi.yml
  format: yaml
  label: propraven-com Storefront API
  slug: propraven-com-storefront-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/propraven-com/openapi/propraven-com-storefront-api-openapi.yml
- filename: propraven-com-verify-api-openapi.yml
  format: yaml
  label: propraven-com Verify API
  slug: propraven-com-verify-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/propraven-com/openapi/propraven-com-verify-api-openapi.yml
- filename: propraven-com-watch-api-openapi.yml
  format: yaml
  label: propraven-com Watch API
  slug: propraven-com-watch-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/propraven-com/openapi/propraven-com-watch-api-openapi.yml
- filename: propraven-com-webhooks-api-openapi.yml
  format: yaml
  label: propraven-com Webhooks API
  slug: propraven-com-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/propraven-com/openapi/propraven-com-webhooks-api-openapi.yml
- filename: propraven-com-zoning-api-openapi.yml
  format: yaml
  label: propraven-com Zoning API
  slug: propraven-com-zoning-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/propraven-com/openapi/propraven-com-zoning-api-openapi.yml
claim_count: 3
description: ''
doc:
  agent_actions:
    stance: conditional
    text: Automated access must use the API key, sign-in, or payment that each interface requires, and must stay within the rate limits, usage limits, and terms of your plan.
  agent_onboarding:
    stance: conditional
    text: You may access the Services by automated means, including scripts, applications, and AI agents acting for you, through our official interfaces
  agent_purchases:
    stance: allowed
    text: x402 is an open protocol that lets an AI agent or other software pay for a single request over the web.
  ai_use:
    stance: unstated
    text: null
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: https://propraven.com/llms.txt
    x-probed: https://propraven.com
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
name: propraven-com
provenance_date: '2026-11-10'
provider_name: propraven-com
provider_slug: propraven-com
slug: propraven-com-ai-preferences
source_date: '2026-11-10'
source_filename: propraven-com-ai-preferences.yml
source_heading: AI Preferences
source_page: https://propraven.com/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: propraven-com\naid: propraven-com\nurl: https://propraven.com/terms\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: conditional\n  text: You may access the Services by automated means, including scripts, applications, and AI agents acting for\n    you, through our official interfaces\nagent_actions:\n  stance: conditional\n  text: Automated access must use the API key, sign-in, or payment that each interface requires, and must stay within\n    the rate limits, usage\
  \ limits, and terms of your plan.\nagent_purchases:\n  stance: allowed\n  text: x402 is an open protocol that lets an AI agent or other software pay for a single request over the web.\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://propraven.com/llms.txt\n  x-probed: https://propraven.com\n"
source_yaml_url: https://artifacts.apis.io/propraven-com/ai-preferences/propraven-com-ai-preferences.yml
stated_fields:
- agent_onboarding
- agent_actions
- agent_purchases
summary_line: 3 quoted statements, read from propraven-com's own page on 2026-11-10.
synthetic: false
tags:
- Real Estate
- Data
- Property Intelligence
- US
---
