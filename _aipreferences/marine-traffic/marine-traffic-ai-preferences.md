---
api_specs:
- filename: marine-traffic-ais-api-api-openapi.yml
  format: yaml
  label: MarineTraffic AIS API
  slug: marine-traffic-ais-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/marine-traffic/openapi/marine-traffic-ais-api-api-openapi.yml
- filename: marine-traffic-balances-api-openapi.yml
  format: yaml
  label: MarineTraffic Balances API
  slug: marine-traffic-balances-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/marine-traffic/openapi/marine-traffic-balances-api-openapi.yml
- filename: marine-traffic-fleets-api-openapi.yml
  format: yaml
  label: MarineTraffic Fleets API
  slug: marine-traffic-fleets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/marine-traffic/openapi/marine-traffic-fleets-api-openapi.yml
- filename: marine-traffic-passage-plans-api-openapi.yml
  format: yaml
  label: MarineTraffic Passage Plans API
  slug: marine-traffic-passage-plans-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/marine-traffic/openapi/marine-traffic-passage-plans-api-openapi.yml
- filename: marine-traffic-port-events-api-openapi.yml
  format: yaml
  label: MarineTraffic Port Events API
  slug: marine-traffic-port-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/marine-traffic/openapi/marine-traffic-port-events-api-openapi.yml
- filename: marine-traffic-ports-information-api-openapi.yml
  format: yaml
  label: MarineTraffic Ports Information API
  slug: marine-traffic-ports-information-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/marine-traffic/openapi/marine-traffic-ports-information-api-openapi.yml
- filename: marine-traffic-reverse-geocoding-api-openapi.yml
  format: yaml
  label: MarineTraffic Reverse Geocoding API
  slug: marine-traffic-reverse-geocoding-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/marine-traffic/openapi/marine-traffic-reverse-geocoding-api-openapi.yml
- filename: marine-traffic-routing-information-api-openapi.yml
  format: yaml
  label: MarineTraffic Routing Information API
  slug: marine-traffic-routing-information-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/marine-traffic/openapi/marine-traffic-routing-information-api-openapi.yml
- filename: marine-traffic-search-vessel-api-openapi.yml
  format: yaml
  label: MarineTraffic Search Vessel API
  slug: marine-traffic-search-vessel-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/marine-traffic/openapi/marine-traffic-search-vessel-api-openapi.yml
- filename: marine-traffic-single-vessel-events-api-openapi.yml
  format: yaml
  label: MarineTraffic Single Vessel Events API
  slug: marine-traffic-single-vessel-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/marine-traffic/openapi/marine-traffic-single-vessel-events-api-openapi.yml
- filename: marine-traffic-vessel-historical-track-api-openapi.yml
  format: yaml
  label: MarineTraffic Vessel Historical Track API
  slug: marine-traffic-vessel-historical-track-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/marine-traffic/openapi/marine-traffic-vessel-historical-track-api-openapi.yml
- filename: marine-traffic-vessel-information-api-openapi.yml
  format: yaml
  label: MarineTraffic Vessel Information API
  slug: marine-traffic-vessel-information-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/marine-traffic/openapi/marine-traffic-vessel-information-api-openapi.yml
- filename: marine-traffic-vessel-positions-legacy-api-api-openapi.yml
  format: yaml
  label: MarineTraffic Vessel Positions (Legacy API) API
  slug: marine-traffic-vessel-positions-legacy-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/marine-traffic/openapi/marine-traffic-vessel-positions-legacy-api-api-openapi.yml
- filename: marine-traffic-voyage-information-api-openapi.yml
  format: yaml
  label: MarineTraffic Voyage Information API
  slug: marine-traffic-voyage-information-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/marine-traffic/openapi/marine-traffic-voyage-information-api-openapi.yml
claim_count: 4
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: not engage in web scraping on Kpler’s Platforms
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: prohibited
    text: use any bot, spider, crawler, scraper, robot, script, automated software, artificial intelligence system, machine learning model, large language model, agent or similar technology to access, extract, analyse, reproduce or process any part of Kpler’s Platforms, the Services or Data
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: null
    x-probed: https://www.marinetraffic.com
  train_ai:
    stance: prohibited
    text: use the Kpler’s Platforms, the Services or the Data for the purpose of training, fine-tuning, validating, benchmarking or developing any artificial intelligence, machine learning or other automated analytical system or model
  train_genai:
    stance: prohibited
    text: use the Kpler’s Platforms, the Services or the Data for the purpose of training, fine-tuning, validating, benchmarking or developing any artificial intelligence, machine learning or other automated analytical system or model
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: MarineTraffic
provenance_date: '2026-11-10'
provider_name: MarineTraffic
provider_slug: marine-traffic
slug: marine-traffic-ai-preferences
source_date: '2026-11-10'
source_filename: marine-traffic-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.kpler.com/company/terms-of-use
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: MarineTraffic\naid: marine-traffic\nurl: https://www.kpler.com/company/terms-of-use\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: use the Kpler’s Platforms, the Services or the Data for the purpose of training, fine-tuning, validating,\n    benchmarking or developing any artificial intelligence, machine learning or other automated analytical system\n    or model\ntrain_genai:\n  stance: prohibited\n  text: use the Kpler’s Platforms, the Services or the Data for the purpose of training, fine-tuning, validating,\n    benchmarking or developing any artificial intelligence, machine learning\
  \ or other automated analytical system\n    or model\nai_use:\n  stance: prohibited\n  text: use any bot, spider, crawler, scraper, robot, script, automated software, artificial intelligence system,\n    machine learning model, large language model, agent or similar technology to access, extract, analyse, reproduce\n    or process any part of Kpler’s Platforms, the Services or Data\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: not engage in web scraping on Kpler’s Platforms\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://www.marinetraffic.com\n"
source_yaml_url: https://artifacts.apis.io/marine-traffic/ai-preferences/marine-traffic-ai-preferences.yml
stated_fields:
- train_ai
- train_genai
- ai_use
- agent_actions
summary_line: 4 quoted statements, read from MarineTraffic's own page on 2026-11-10.
synthetic: false
tags:
- AIS
- Maritime
- Vessel Tracking
- Shipping
- Ports
- Voyage Forecasting
- Geospatial
- Kpler
---
