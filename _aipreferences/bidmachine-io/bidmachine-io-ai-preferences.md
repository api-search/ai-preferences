---
api_specs:
- filename: bidmachine-io-authentication-api-openapi.yml
  format: yaml
  label: BidMachine Authentication API
  slug: bidmachine-io-authentication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bidmachine-io/openapi/bidmachine-io-authentication-api-openapi.yml
- filename: bidmachine-io-placements-api-openapi.yml
  format: yaml
  label: BidMachine Placements API
  slug: bidmachine-io-placements-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bidmachine-io/openapi/bidmachine-io-placements-api-openapi.yml
- filename: bidmachine-io-reporting-api-openapi.yml
  format: yaml
  label: BidMachine Reporting API
  slug: bidmachine-io-reporting-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bidmachine-io/openapi/bidmachine-io-reporting-api-openapi.yml
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: You shall not authorize or encourage any third party to generate fraudulent impressions of or fraudulent clicks on any advertisement, including but not limited to, through repeated manual clicks, the use of robots or other automated query tools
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
    x-probed: https://bidmachine.io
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
name: BidMachine
provenance_date: '2026-11-09'
provider_name: BidMachine
provider_slug: bidmachine-io
slug: bidmachine-io-ai-preferences
source_date: '2026-11-09'
source_filename: bidmachine-io-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.bidmachine.com/terms-of-service
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: BidMachine\naid: bidmachine-io\nurl: https://www.bidmachine.com/terms-of-service\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: You shall not authorize or encourage any third party to generate fraudulent impressions of or fraudulent\n    clicks on any advertisement, including but not limited to, through repeated manual clicks, the use of robots\n    or other automated query tools\nagent_purchases:\n\
  \  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://bidmachine.io\n"
source_yaml_url: https://artifacts.apis.io/bidmachine-io/ai-preferences/bidmachine-io-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from BidMachine's own page on 2026-11-09.
synthetic: false
tags:
- Advertising
- AdTech
- Mobile Advertising
- Ad Exchange
- Ad Mediation
- In-App Bidding
- OpenRTB
- App Monetization
- Programmatic Advertising
- Mobile SDK
- Reporting
- Company
---
