---
api_specs:
- filename: cyble-domain-api-openapi.yml
  format: yaml
  label: Cyble Domain API
  slug: cyble-domain-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cyble/openapi/cyble-domain-api-openapi.yml
- filename: cyble-exposedbuckets-api-openapi.yml
  format: yaml
  label: Cyble Exposed Buckets API
  slug: cyble-exposedbuckets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cyble/openapi/cyble-exposedbuckets-api-openapi.yml
- filename: cyble-exposedfiles-api-openapi.yml
  format: yaml
  label: Cyble Exposed Files API
  slug: cyble-exposedfiles-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cyble/openapi/cyble-exposedfiles-api-openapi.yml
- filename: cyble-fields-api-openapi.yml
  format: yaml
  label: Cyble Fields API
  slug: cyble-fields-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cyble/openapi/cyble-fields-api-openapi.yml
- filename: cyble-health-api-openapi.yml
  format: yaml
  label: Cyble Health API
  slug: cyble-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cyble/openapi/cyble-health-api-openapi.yml
- filename: cyble-hosts-api-openapi.yml
  format: yaml
  label: Cyble Hosts API
  slug: cyble-hosts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cyble/openapi/cyble-hosts-api-openapi.yml
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: take any action and/or method allowing the extraction of data, any action of automatic reading of data, of data extraction, targeting the Service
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
    llms_txt_url: https://cyble.com/llms.txt
    x-probed: https://cyble.com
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
name: Cyble
provenance_date: '2026-11-09'
provider_name: Cyble
provider_slug: cyble
slug: cyble-ai-preferences
source_date: '2026-11-09'
source_filename: cyble-ai-preferences.yml
source_heading: AI Preferences
source_page: https://search.odin.io/terms-of-service
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Cyble\naid: cyble\nurl: https://search.odin.io/terms-of-service\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: take any action and/or method allowing the extraction of data, any action of automatic reading of data,\n    of data extraction, targeting the Service\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n \
  \ llms_txt_url: https://cyble.com/llms.txt\n  x-probed: https://cyble.com\n"
source_yaml_url: https://artifacts.apis.io/cyble/ai-preferences/cyble-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from Cyble's own page on 2026-11-09.
synthetic: false
tags:
- Threat Intelligence
- Cybersecurity
- Attack Surface Management
- Internet Scanning
- Dark Web Monitoring
- Vulnerability Management
- CVE
- Exposed Buckets
- Domain Intelligence
- WHOIS
- OSINT
- Security
- A2A
---
