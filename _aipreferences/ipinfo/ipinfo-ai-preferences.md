---
api_specs:
- filename: ipinfo-abuse-api-openapi.yml
  format: yaml
  label: IPinfo Abuse API
  slug: ipinfo-abuse-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ipinfo/openapi/ipinfo-abuse-api-openapi.yml
- filename: ipinfo-asn-api-openapi.yml
  format: yaml
  label: IPinfo Asn API
  slug: ipinfo-asn-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ipinfo/openapi/ipinfo-asn-api-openapi.yml
- filename: ipinfo-carrier-api-openapi.yml
  format: yaml
  label: IPinfo Carrier API
  slug: ipinfo-carrier-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ipinfo/openapi/ipinfo-carrier-api-openapi.yml
- filename: ipinfo-company-api-openapi.yml
  format: yaml
  label: IPinfo Company API
  slug: ipinfo-company-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ipinfo/openapi/ipinfo-company-api-openapi.yml
- filename: ipinfo-domains-api-openapi.yml
  format: yaml
  label: IPinfo Domains API
  slug: ipinfo-domains-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ipinfo/openapi/ipinfo-domains-api-openapi.yml
- filename: ipinfo-general-api-openapi.yml
  format: yaml
  label: IPinfo General API
  slug: ipinfo-general-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ipinfo/openapi/ipinfo-general-api-openapi.yml
- filename: ipinfo-ipinfo-core-api-openapi.yml
  format: yaml
  label: IPinfo Core API
  slug: ipinfo-ipinfo-core-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ipinfo/openapi/ipinfo-ipinfo-core-api-openapi.yml
- filename: ipinfo-ipinfo-lite-api-openapi.yml
  format: yaml
  label: IPinfo Lite API
  slug: ipinfo-ipinfo-lite-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ipinfo/openapi/ipinfo-ipinfo-lite-api-openapi.yml
- filename: ipinfo-ipinfo-max-api-openapi.yml
  format: yaml
  label: IPinfo Max API
  slug: ipinfo-ipinfo-max-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ipinfo/openapi/ipinfo-ipinfo-max-api-openapi.yml
- filename: ipinfo-ipinfo-plus-api-openapi.yml
  format: yaml
  label: IPinfo Plus API
  slug: ipinfo-ipinfo-plus-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ipinfo/openapi/ipinfo-ipinfo-plus-api-openapi.yml
- filename: ipinfo-places-api-openapi.yml
  format: yaml
  label: IPinfo Places API
  slug: ipinfo-places-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ipinfo/openapi/ipinfo-places-api-openapi.yml
- filename: ipinfo-privacy-detection-api-openapi.yml
  format: yaml
  label: IPinfo privacy detection API
  slug: ipinfo-privacy-detection-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ipinfo/openapi/ipinfo-privacy-detection-api-openapi.yml
- filename: ipinfo-privacy-detection-extended-api-openapi.yml
  format: yaml
  label: IPinfo privacy detection extended API
  slug: ipinfo-privacy-detection-extended-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ipinfo/openapi/ipinfo-privacy-detection-extended-api-openapi.yml
- filename: ipinfo-ranges-api-openapi.yml
  format: yaml
  label: IPinfo Ranges API
  slug: ipinfo-ranges-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ipinfo/openapi/ipinfo-ranges-api-openapi.yml
- filename: ipinfo-residential-proxy-detection-api-openapi.yml
  format: yaml
  label: IPinfo residential proxy detection API
  slug: ipinfo-residential-proxy-detection-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ipinfo/openapi/ipinfo-residential-proxy-detection-api-openapi.yml
- filename: ipinfo-single-api-openapi.yml
  format: yaml
  label: IPinfo Single API
  slug: ipinfo-single-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ipinfo/openapi/ipinfo-single-api-openapi.yml
- filename: ipinfo-whois-api-openapi.yml
  format: yaml
  label: IPinfo Whois API
  slug: ipinfo-whois-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ipinfo/openapi/ipinfo-whois-api-openapi.yml
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: use any robot, spider, site search/retrieval application or other manual or automatic program or device to retrieve, index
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
    x-probed: https://ipinfo.io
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
name: IPinfo
provenance_date: '2026-11-09'
provider_name: IPinfo
provider_slug: ipinfo
slug: ipinfo-ai-preferences
source_date: '2026-11-09'
source_filename: ipinfo-ai-preferences.yml
source_heading: AI Preferences
source_page: https://ipinfo.io/terms-of-service
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: IPinfo\naid: ipinfo\nurl: https://ipinfo.io/terms-of-service\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: use any robot, spider, site search/retrieval application or other manual or automatic program or device\n    to retrieve, index\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed:\
  \ https://ipinfo.io\n"
source_yaml_url: https://artifacts.apis.io/ipinfo/ai-preferences/ipinfo-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from IPinfo's own page on 2026-11-09.
synthetic: false
tags:
- IP Intelligence
- IP Geolocation
- ASN
- Privacy Detection
- VPN Detection
- Threat Intelligence
- Network Data
- Mobile Carrier
- WHOIS
- Public APIs
- Development
---
