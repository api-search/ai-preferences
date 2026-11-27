---
api_specs:
- filename: dnsdoctor-dev-domains-api-openapi.yml
  format: yaml
  label: DNS Doctor Domains API
  slug: dnsdoctor-dev-domains-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dnsdoctor-dev/openapi/dnsdoctor-dev-domains-api-openapi.yml
- filename: dnsdoctor-dev-monitoring-api-openapi.yml
  format: yaml
  label: DNS Doctor Monitoring API
  slug: dnsdoctor-dev-monitoring-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dnsdoctor-dev/openapi/dnsdoctor-dev-monitoring-api-openapi.yml
- filename: dnsdoctor-dev-scan-api-openapi.yml
  format: yaml
  label: DNS Doctor Scan API
  slug: dnsdoctor-dev-scan-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dnsdoctor-dev/openapi/dnsdoctor-dev-scan-api-openapi.yml
- filename: dnsdoctor-dev-tools-api-openapi.yml
  format: yaml
  label: DNS Doctor Tools API
  slug: dnsdoctor-dev-tools-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dnsdoctor-dev/openapi/dnsdoctor-dev-tools-api-openapi.yml
- filename: dnsdoctor-dev-watch-api-openapi.yml
  format: yaml
  label: DNS Doctor Watch API
  slug: dnsdoctor-dev-watch-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dnsdoctor-dev/openapi/dnsdoctor-dev-watch-api-openapi.yml
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: conditional
    text: We may suspend access that abuses the service.
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: allowed
    text: Beyond the free rate limit, our public API offers agents a paid burst lane over the x402 protocol
  ai_use:
    stance: unstated
    text: null
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: true
    llms_txt_url: https://dnsdoctor.dev/llms.txt
    x-probed: https://dnsdoctor.dev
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
name: DNS Doctor
provenance_date: '2026-11-09'
provider_name: DNS Doctor
provider_slug: dnsdoctor-dev
slug: dnsdoctor-dev-ai-preferences
source_date: '2026-11-09'
source_filename: dnsdoctor-dev-ai-preferences.yml
source_heading: AI Preferences
source_page: https://dnsdoctor.dev/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: DNS Doctor\naid: dnsdoctor-dev\nurl: https://dnsdoctor.dev/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: conditional\n  text: We may suspend access that abuses the service.\nagent_purchases:\n  stance: allowed\n  text: Beyond the free rate limit, our public API offers agents a paid burst lane over the x402 protocol\nsignals:\n  aipref_header: false\n  content_signals: true\n  ai_txt_url: null\n  llms_txt_url:\
  \ https://dnsdoctor.dev/llms.txt\n  x-probed: https://dnsdoctor.dev\n"
source_yaml_url: https://artifacts.apis.io/dnsdoctor-dev/ai-preferences/dnsdoctor-dev-ai-preferences.yml
stated_fields:
- agent_actions
- agent_purchases
summary_line: 2 quoted statements, read from DNS Doctor's own page on 2026-11-09.
synthetic: false
tags:
- DNS
- DNS Tools
- Email Authentication
- Web Application
---
