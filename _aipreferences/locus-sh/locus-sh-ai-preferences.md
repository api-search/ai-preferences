---
api_specs:
- filename: locus-sh-homebasemaster-api-openapi.yml
  format: yaml
  label: Locus HomebaseMaster API
  slug: locus-sh-homebasemaster-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/locus-sh/openapi/locus-sh-homebasemaster-api-openapi.yml
- filename: locus-sh-order-api-openapi.yml
  format: yaml
  label: Locus Order API
  slug: locus-sh-order-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/locus-sh/openapi/locus-sh-order-api-openapi.yml
- filename: locus-sh-orderserviceability-api-openapi.yml
  format: yaml
  label: Locus OrderServiceability API
  slug: locus-sh-orderserviceability-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/locus-sh/openapi/locus-sh-orderserviceability-api-openapi.yml
- filename: locus-sh-personnelmaster-api-openapi.yml
  format: yaml
  label: Locus PersonnelMaster API
  slug: locus-sh-personnelmaster-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/locus-sh/openapi/locus-sh-personnelmaster-api-openapi.yml
- filename: locus-sh-rider-api-openapi.yml
  format: yaml
  label: Locus Rider API
  slug: locus-sh-rider-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/locus-sh/openapi/locus-sh-rider-api-openapi.yml
- filename: locus-sh-riderpersona-api-openapi.yml
  format: yaml
  label: Locus RiderPersona API
  slug: locus-sh-riderpersona-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/locus-sh/openapi/locus-sh-riderpersona-api-openapi.yml
- filename: locus-sh-roster-api-openapi.yml
  format: yaml
  label: Locus Roster API
  slug: locus-sh-roster-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/locus-sh/openapi/locus-sh-roster-api-openapi.yml
- filename: locus-sh-servicetype-api-openapi.yml
  format: yaml
  label: Locus ServiceType API
  slug: locus-sh-servicetype-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/locus-sh/openapi/locus-sh-servicetype-api-openapi.yml
- filename: locus-sh-servicetypeconfiguration-api-openapi.yml
  format: yaml
  label: Locus ServiceTypeConfiguration API
  slug: locus-sh-servicetypeconfiguration-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/locus-sh/openapi/locus-sh-servicetypeconfiguration-api-openapi.yml
- filename: locus-sh-shifttag-api-openapi.yml
  format: yaml
  label: Locus ShiftTag API
  slug: locus-sh-shifttag-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/locus-sh/openapi/locus-sh-shifttag-api-openapi.yml
- filename: locus-sh-teammaster-api-openapi.yml
  format: yaml
  label: Locus TeamMaster API
  slug: locus-sh-teammaster-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/locus-sh/openapi/locus-sh-teammaster-api-openapi.yml
- filename: locus-sh-transporter-api-openapi.yml
  format: yaml
  label: Locus Transporter API
  slug: locus-sh-transporter-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/locus-sh/openapi/locus-sh-transporter-api-openapi.yml
- filename: locus-sh-vehicle-api-openapi.yml
  format: yaml
  label: Locus Vehicle API
  slug: locus-sh-vehicle-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/locus-sh/openapi/locus-sh-vehicle-api-openapi.yml
- filename: locus-sh-vehiclemodel-api-openapi.yml
  format: yaml
  label: Locus VehicleModel API
  slug: locus-sh-vehiclemodel-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/locus-sh/openapi/locus-sh-vehiclemodel-api-openapi.yml
- filename: locus-sh-location-master-api-openapi.yml
  format: yaml
  label: Locus Location Master API
  slug: locus-sh-location-master-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/locus-sh/openapi/locus-sh-location-master-api-openapi.yml
- filename: locus-sh-sku-master-api-openapi.yml
  format: yaml
  label: Locus SKU Master API
  slug: locus-sh-sku-master-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/locus-sh/openapi/locus-sh-sku-master-api-openapi.yml
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: usedataminingtools,robots,spiders,otherautomateddevices,ormanualprocessestomonitororcopytheServicesoranyportionthereof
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
    llms_txt_url: https://locus.sh/llms.txt
    x-probed: https://locus.sh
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
name: Locus
provenance_date: '2026-11-09'
provider_name: Locus
provider_slug: locus-sh
slug: locus-sh-ai-preferences
source_date: '2026-11-09'
source_filename: locus-sh-ai-preferences.yml
source_heading: AI Preferences
source_page: https://locus.sh/documents/MaraLabsTermsOfUse.pdf
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Locus\naid: locus-sh\nurl: https://locus.sh/documents/MaraLabsTermsOfUse.pdf\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: usedataminingtools,robots,spiders,otherautomateddevices,ormanualprocessestomonitororcopytheServicesoranyportionthereof\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://locus.sh/llms.txt\n\
  \  x-probed: https://locus.sh\n"
source_yaml_url: https://artifacts.apis.io/locus-sh/ai-preferences/locus-sh-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from Locus's own page on 2026-11-09.
synthetic: false
tags:
- Logistics
- Last Mile Delivery
- Route Optimization
- Dispatch Planning
- Transportation Management
- Fleet Management
- Supply Chain
- Order Management
- Fulfillment
- Track and Trace
- Retail
- E-Commerce
- Artificial Intelligence
- India
---
