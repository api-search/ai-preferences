---
api_specs:
- filename: domaintools-flex-search-api-openapi.yml
  format: yaml
  label: DomainTools Flex search API
  slug: domaintools-flex-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/domaintools/openapi/domaintools-flex-search-api-openapi.yml
- filename: domaintools-information-api-openapi.yml
  format: yaml
  label: DomainTools Information API
  slug: domaintools-information-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/domaintools/openapi/domaintools-information-api-openapi.yml
- filename: domaintools-iris-detect-api-openapi.yml
  format: yaml
  label: DomainTools Iris Detect API
  slug: domaintools-iris-detect-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/domaintools/openapi/domaintools-iris-detect-api-openapi.yml
- filename: domaintools-iris-enrich-api-openapi.yml
  format: yaml
  label: DomainTools Iris Enrich API
  slug: domaintools-iris-enrich-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/domaintools/openapi/domaintools-iris-enrich-api-openapi.yml
- filename: domaintools-iris-investigate-api-openapi.yml
  format: yaml
  label: DomainTools Iris Investigate API
  slug: domaintools-iris-investigate-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/domaintools/openapi/domaintools-iris-investigate-api-openapi.yml
- filename: domaintools-lookups-api-openapi.yml
  format: yaml
  label: DomainTools Lookups API
  slug: domaintools-lookups-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/domaintools/openapi/domaintools-lookups-api-openapi.yml
- filename: domaintools-monitors-api-openapi.yml
  format: yaml
  label: DomainTools Monitors API
  slug: domaintools-monitors-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/domaintools/openapi/domaintools-monitors-api-openapi.yml
- filename: domaintools-ping-api-openapi.yml
  format: yaml
  label: DomainTools Ping API
  slug: domaintools-ping-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/domaintools/openapi/domaintools-ping-api-openapi.yml
- filename: domaintools-rate-limit-api-openapi.yml
  format: yaml
  label: DomainTools Rate Limit API
  slug: domaintools-rate-limit-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/domaintools/openapi/domaintools-rate-limit-api-openapi.yml
- filename: domaintools-rdata-lookups-api-openapi.yml
  format: yaml
  label: DomainTools rdata Lookups API
  slug: domaintools-rdata-lookups-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/domaintools/openapi/domaintools-rdata-lookups-api-openapi.yml
- filename: domaintools-rrset-lookups-api-openapi.yml
  format: yaml
  label: DomainTools rrset Lookups API
  slug: domaintools-rrset-lookups-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/domaintools/openapi/domaintools-rrset-lookups-api-openapi.yml
- filename: domaintools-siebatchd-api-openapi.yml
  format: yaml
  label: DomainTools Siebatchd API
  slug: domaintools-siebatchd-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/domaintools/openapi/domaintools-siebatchd-api-openapi.yml
claim_count: 3
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: You may not use any “deep-link”, “page-scrape”, “robot”, “spider” or other automatic device, program, algorithm or methodology, or any similar or equivalent manual process, to access, acquire, copy or monitor any portion of the Service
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
    llms_txt_url: https://www.domaintools.com/llms.txt
    x-probed: https://www.domaintools.com
  train_ai:
    stance: prohibited
    text: You agree not to use the Service or DomainTools Data to train machine learning algorithms
  train_genai:
    stance: prohibited
    text: agree not to input the DomainTools Data into any generative artificial intelligence (AI) applications.
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: DomainTools
provenance_date: '2026-11-09'
provider_name: DomainTools
provider_slug: domaintools
slug: domaintools-ai-preferences
source_date: '2026-11-09'
source_filename: domaintools-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.domaintools.com/policies/terms-of-service
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: DomainTools\naid: domaintools\nurl: https://www.domaintools.com/policies/terms-of-service\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: You agree not to use the Service or DomainTools Data to train machine learning algorithms\ntrain_genai:\n  stance: prohibited\n  text: agree not to input the DomainTools Data into any generative artificial intelligence (AI) applications.\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: You may not use any “deep-link”, “page-scrape”, “robot”, “spider” or other\
  \ automatic device, program, algorithm\n    or methodology, or any similar or equivalent manual process, to access, acquire, copy or monitor any portion\n    of the Service\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://www.domaintools.com/llms.txt\n  x-probed: https://www.domaintools.com\n"
source_yaml_url: https://artifacts.apis.io/domaintools/ai-preferences/domaintools-ai-preferences.yml
stated_fields:
- train_ai
- train_genai
- agent_actions
summary_line: 3 quoted statements, read from DomainTools's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Threat Intelligence
- Domain Intelligence
- DNS
- WHOIS
- Passive DNS
- Cybersecurity
- Domain Monitoring
- Risk Scoring
- Security
---
