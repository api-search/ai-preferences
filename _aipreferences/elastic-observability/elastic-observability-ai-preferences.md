---
api_specs:
- filename: elastic-observability-server-info-api-openapi.yml
  format: yaml
  label: Elastic Observability Server Info API
  slug: elastic-observability-server-info-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/elastic-observability/openapi/elastic-observability-server-info-api-openapi.yml
- filename: elastic-observability-agent-config-api-openapi.yml
  format: yaml
  label: Elastic Observability agent config API
  slug: elastic-observability-agent-config-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/elastic-observability/openapi/elastic-observability-agent-config-api-openapi.yml
- filename: elastic-observability-event-intake-api-openapi.yml
  format: yaml
  label: Elastic Observability event intake API
  slug: elastic-observability-event-intake-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/elastic-observability/openapi/elastic-observability-event-intake-api-openapi.yml
- filename: elastic-observability-opentelemetry-intake-api-openapi.yml
  format: yaml
  label: Elastic Observability opentelemetry intake API
  slug: elastic-observability-opentelemetry-intake-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/elastic-observability/openapi/elastic-observability-opentelemetry-intake-api-openapi.yml
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: 'You may not (nor permit any third party to) use the Site, or any part of the Site, to: "deep-link", "page scrape" or deploy to the Site any robot, spider, scraper, website search/retrieval application'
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
    llms_txt_url: https://www.elastic.co/llms.txt
    x-probed: https://www.elastic.co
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
name: Elastic Observability
provenance_date: '2026-11-09'
provider_name: Elastic Observability
provider_slug: elastic-observability
slug: elastic-observability-ai-preferences
source_date: '2026-11-09'
source_filename: elastic-observability-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.elastic.co/legal/terms-of-use
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Elastic Observability\naid: elastic-observability\nurl: https://www.elastic.co/legal/terms-of-use\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: 'You may not (nor permit any third party to) use the Site, or any part of the Site, to: \"deep-link\", \"page\n    scrape\" or deploy to the Site any robot, spider, scraper, website search/retrieval application'\nagent_purchases:\n  stance: unstated\n\
  \  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://www.elastic.co/llms.txt\n  x-probed: https://www.elastic.co\n"
source_yaml_url: https://artifacts.apis.io/elastic-observability/ai-preferences/elastic-observability-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from Elastic Observability's own page on 2026-11-09.
synthetic: false
tags:
- AIOps
- Observability
- APM
- Logging
- Metrics
- Tracing
- OpenTelemetry
- Monitoring
- Telemetry
---
