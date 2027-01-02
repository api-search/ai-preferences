---
api_specs:
- filename: atatravel-cloud-buildings-api-openapi.yml
  format: yaml
  label: ATA Travel Buildings API
  slug: atatravel-cloud-buildings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/atatravel-cloud/openapi/atatravel-cloud-buildings-api-openapi.yml
- filename: atatravel-cloud-commercial-api-openapi.yml
  format: yaml
  label: ATA Travel Commercial API
  slug: atatravel-cloud-commercial-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/atatravel-cloud/openapi/atatravel-cloud-commercial-api-openapi.yml
- filename: atatravel-cloud-discovery-api-openapi.yml
  format: yaml
  label: ATA Travel Discovery API
  slug: atatravel-cloud-discovery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/atatravel-cloud/openapi/atatravel-cloud-discovery-api-openapi.yml
- filename: atatravel-cloud-properties-api-openapi.yml
  format: yaml
  label: ATA Travel Properties API
  slug: atatravel-cloud-properties-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/atatravel-cloud/openapi/atatravel-cloud-properties-api-openapi.yml
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: conditional
    text: Clients must not scrape, overload, misrepresent, or bypass traveler approval requirements for booking actions.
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
    llms_txt_url: https://atatravel.cloud/llms.txt
    x-probed: https://atatravel.cloud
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
name: ATA Travel
provenance_date: '2026-11-09'
provider_name: ATA Travel
provider_slug: atatravel-cloud
slug: atatravel-cloud-ai-preferences
source_date: '2026-11-09'
source_filename: atatravel-cloud-ai-preferences.yml
source_heading: AI Preferences
source_page: https://atatravel.cloud/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: ATA Travel\naid: atatravel-cloud\nurl: https://atatravel.cloud/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: conditional\n  text: Clients must not scrape, overload, misrepresent, or bypass traveler approval requirements for booking actions.\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://atatravel.cloud/llms.txt\n\
  \  x-probed: https://atatravel.cloud\n"
source_yaml_url: https://artifacts.apis.io/atatravel-cloud/ai-preferences/atatravel-cloud-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from ATA Travel's own page on 2026-11-09.
synthetic: false
tags:
- Travel
- Artificial Intelligence
- Booking
- Accommodation
- Software-as-a-Service
- no commission
---
