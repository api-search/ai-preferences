---
api_specs:
- filename: tomtom-additional-data-api-openapi.yml
  format: yaml
  label: TomTom Additional Data API
  slug: tomtom-additional-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tomtom/openapi/tomtom-additional-data-api-openapi.yml
- filename: tomtom-batch-routing-api-openapi.yml
  format: yaml
  label: TomTom Batch Routing API
  slug: tomtom-batch-routing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tomtom/openapi/tomtom-batch-routing-api-openapi.yml
- filename: tomtom-copyrights-api-openapi.yml
  format: yaml
  label: TomTom Copyrights API
  slug: tomtom-copyrights-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tomtom/openapi/tomtom-copyrights-api-openapi.yml
- filename: tomtom-filters-api-openapi.yml
  format: yaml
  label: TomTom Filters API
  slug: tomtom-filters-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tomtom/openapi/tomtom-filters-api-openapi.yml
- filename: tomtom-geocoding-api-openapi.yml
  format: yaml
  label: TomTom Geocoding API
  slug: tomtom-geocoding-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tomtom/openapi/tomtom-geocoding-api-openapi.yml
- filename: tomtom-raster-api-openapi.yml
  format: yaml
  label: TomTom Raster API
  slug: tomtom-raster-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tomtom/openapi/tomtom-raster-api-openapi.yml
- filename: tomtom-reachable-range-api-openapi.yml
  format: yaml
  label: TomTom Reachable Range API
  slug: tomtom-reachable-range-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tomtom/openapi/tomtom-reachable-range-api-openapi.yml
- filename: tomtom-reverse-geocoding-api-openapi.yml
  format: yaml
  label: TomTom Reverse Geocoding API
  slug: tomtom-reverse-geocoding-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tomtom/openapi/tomtom-reverse-geocoding-api-openapi.yml
- filename: tomtom-routing-api-openapi.yml
  format: yaml
  label: TomTom Routing API
  slug: tomtom-routing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tomtom/openapi/tomtom-routing-api-openapi.yml
- filename: tomtom-search-api-openapi.yml
  format: yaml
  label: TomTom Search API
  slug: tomtom-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tomtom/openapi/tomtom-search-api-openapi.yml
- filename: tomtom-traffic-flow-api-openapi.yml
  format: yaml
  label: TomTom Traffic Flow API
  slug: tomtom-traffic-flow-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tomtom/openapi/tomtom-traffic-flow-api-openapi.yml
- filename: tomtom-traffic-incidents-api-openapi.yml
  format: yaml
  label: TomTom Traffic Incidents API
  slug: tomtom-traffic-incidents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tomtom/openapi/tomtom-traffic-incidents-api-openapi.yml
- filename: tomtom-traffic-tiles-api-openapi.yml
  format: yaml
  label: TomTom Traffic Tiles API
  slug: tomtom-traffic-tiles-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tomtom/openapi/tomtom-traffic-tiles-api-openapi.yml
- filename: tomtom-vector-api-openapi.yml
  format: yaml
  label: TomTom Vector API
  slug: tomtom-vector-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tomtom/openapi/tomtom-vector-api-openapi.yml
- filename: tomtom-wms-wmts-api-openapi.yml
  format: yaml
  label: TomTom WMS / WMTS API
  slug: tomtom-wms-wmts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tomtom/openapi/tomtom-wms-wmts-api-openapi.yml
claim_count: 3
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: attempt to access the Content other than through the Maps APIs and not attempt to access the source of the Maps APIs;
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: conditional
    text: use or permit the Licensed Products to be used in connection with any machine learning, AI algorithm or other software related process where the Licensed Products or any information contained within the Licensed Products would be stored or retained in any Public Reference Data Set
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: null
    x-probed: https://www.tomtom.com
  train_ai:
    stance: conditional
    text: use or permit the Licensed Products to be used in connection with any machine learning, AI algorithm or other software related process where the Licensed Products or any information contained within the Licensed Products would be stored or retained in any Public Reference Data Set
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: TomTom
provenance_date: '2026-11-10'
provider_name: TomTom
provider_slug: tomtom
slug: tomtom-ai-preferences
source_date: '2026-11-10'
source_filename: tomtom-ai-preferences.yml
source_heading: AI Preferences
source_page: https://docs.tomtom.com/legal/terms-and-conditions
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: TomTom\naid: tomtom\nurl: https://docs.tomtom.com/legal/terms-and-conditions\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: conditional\n  text: use or permit the Licensed Products to be used in connection with any machine learning, AI algorithm or\n    other software related process where the Licensed Products or any information contained within the Licensed\n    Products would be stored or retained in any Public Reference Data Set\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: conditional\n  text: use or permit the Licensed Products to be used in connection with any machine learning,\
  \ AI algorithm or\n    other software related process where the Licensed Products or any information contained within the Licensed\n    Products would be stored or retained in any Public Reference Data Set\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: attempt to access the Content other than through the Maps APIs and not attempt to access the source of the\n    Maps APIs;\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://www.tomtom.com\n"
source_yaml_url: https://artifacts.apis.io/tomtom/ai-preferences/tomtom-ai-preferences.yml
stated_fields:
- train_ai
- ai_use
- agent_actions
summary_line: 3 quoted statements, read from TomTom's own page on 2026-11-10.
synthetic: false
tags:
- Maps
- Traffic
- Transportation
- Navigation
- Location
- Geospatial
- Routing
- Geocoding
- Mobility
---
