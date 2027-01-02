---
api_specs:
- filename: greynoise-callback-api-openapi.yml
  format: yaml
  label: GreyNoise Intelligence Callback API
  slug: greynoise-callback-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/greynoise/openapi/greynoise-callback-api-openapi.yml
- filename: greynoise-community-api-openapi.yml
  format: yaml
  label: GreyNoise Intelligence Community API
  slug: greynoise-community-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/greynoise/openapi/greynoise-community-api-openapi.yml
- filename: greynoise-cve-api-openapi.yml
  format: yaml
  label: GreyNoise Intelligence CVE API
  slug: greynoise-cve-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/greynoise/openapi/greynoise-cve-api-openapi.yml
- filename: greynoise-gnql-api-openapi.yml
  format: yaml
  label: GreyNoise Intelligence GNQL API
  slug: greynoise-gnql-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/greynoise/openapi/greynoise-gnql-api-openapi.yml
- filename: greynoise-ip-lookup-api-openapi.yml
  format: yaml
  label: GreyNoise Intelligence IP Lookup API
  slug: greynoise-ip-lookup-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/greynoise/openapi/greynoise-ip-lookup-api-openapi.yml
- filename: greynoise-ip-timeline-api-openapi.yml
  format: yaml
  label: GreyNoise Intelligence IP Timeline API
  slug: greynoise-ip-timeline-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/greynoise/openapi/greynoise-ip-timeline-api-openapi.yml
- filename: greynoise-recall-api-openapi.yml
  format: yaml
  label: GreyNoise Intelligence Recall API
  slug: greynoise-recall-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/greynoise/openapi/greynoise-recall-api-openapi.yml
- filename: greynoise-sessions-api-openapi.yml
  format: yaml
  label: GreyNoise Intelligence Sessions API
  slug: greynoise-sessions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/greynoise/openapi/greynoise-sessions-api-openapi.yml
- filename: greynoise-tags-api-openapi.yml
  format: yaml
  label: GreyNoise Intelligence Tags API
  slug: greynoise-tags-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/greynoise/openapi/greynoise-tags-api-openapi.yml
- filename: greynoise-utility-api-openapi.yml
  format: yaml
  label: GreyNoise Intelligence Utility API
  slug: greynoise-utility-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/greynoise/openapi/greynoise-utility-api-openapi.yml
- filename: greynoise-app-greynoise-settings-api-openapi.yml
  format: yaml
  label: GreyNoise Intelligence App Greynoise Settings API
  slug: greynoise-app-greynoise-settings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/greynoise/openapi/greynoise-app-greynoise-settings-api-openapi.yml
- filename: greynoise-blocklists-api-openapi.yml
  format: yaml
  label: GreyNoise Intelligence Blocklists API
  slug: greynoise-blocklists-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/greynoise/openapi/greynoise-blocklists-api-openapi.yml
- filename: greynoise-business-service-intelligence-api-openapi.yml
  format: yaml
  label: GreyNoise Intelligence Business Service Intelligence API
  slug: greynoise-business-service-intelligence-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/greynoise/openapi/greynoise-business-service-intelligence-api-openapi.yml
- filename: greynoise-psychic-api-openapi.yml
  format: yaml
  label: GreyNoise Intelligence Psychic API
  slug: greynoise-psychic-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/greynoise/openapi/greynoise-psychic-api-openapi.yml
- filename: greynoise-threat-briefs-api-openapi.yml
  format: yaml
  label: GreyNoise Intelligence Threat Briefs API
  slug: greynoise-threat-briefs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/greynoise/openapi/greynoise-threat-briefs-api-openapi.yml
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: unstated
    text: null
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
    x-probed: https://www.greynoise.io
  train_ai:
    stance: prohibited
    text: use GreyNoise Data, in whole or in part, to (A) train, develop, fine-tune, validate, modify, update, or otherwise improve any machine learning model, artificial intelligence system, or similar technology
  train_genai:
    stance: prohibited
    text: including but not limited to large language models, neural networks, and generative AI systems
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: GreyNoise Intelligence
provenance_date: '2026-11-09'
provider_name: GreyNoise Intelligence
provider_slug: greynoise
slug: greynoise-ai-preferences
source_date: '2026-11-09'
source_filename: greynoise-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.greynoise.io/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: GreyNoise Intelligence\naid: greynoise\nurl: https://www.greynoise.io/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: use GreyNoise Data, in whole or in part, to (A) train, develop, fine-tune, validate, modify, update, or\n    otherwise improve any machine learning model, artificial intelligence system, or similar technology\ntrain_genai:\n  stance: prohibited\n  text: including but not limited to large language models, neural networks, and generative AI systems\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance:\
  \ unstated\n  text: null\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://www.greynoise.io\n"
source_yaml_url: https://artifacts.apis.io/greynoise/ai-preferences/greynoise-ai-preferences.yml
stated_fields:
- train_ai
- train_genai
summary_line: 2 quoted statements, read from GreyNoise Intelligence's own page on 2026-11-09.
synthetic: false
tags:
- Security
- Threat Intelligence
- Cybersecurity
- IP Reputation
- Vulnerability Management
- Network Telemetry
- SOC Automation
- Public APIs
---
