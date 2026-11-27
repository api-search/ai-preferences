---
api_specs:
- filename: splunk-data-inputs-api-openapi.yml
  format: yaml
  label: Splunk Data Inputs API
  slug: splunk-data-inputs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/splunk/openapi/splunk-data-inputs-api-openapi.yml
- filename: splunk-index-api-openapi.yml
  format: yaml
  label: Splunk Index API
  slug: splunk-index-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/splunk/openapi/splunk-index-api-openapi.yml
- filename: splunk-search-api-openapi.yml
  format: yaml
  label: Splunk Search API
  slug: splunk-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/splunk/openapi/splunk-search-api-openapi.yml
claim_count: 3
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: Use any robot, spider, site search/retrieval application or other manual or automatic device to retrieve, index, “scrape,” “data mine” or in any way reproduce or circumvent the navigational structure or presentation of the Site, without Splunk’s express prior, written consent.
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: allowed
    text: As the AI Search services primarily summarize, search and create content from Splunk-originated source documents
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: null
    x-probed: https://www.splunk.com
  train_ai:
    stance: prohibited
    text: You may not use AI Search to develop machine learning models, related technology, or to create any competing products or services.
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Splunk
provenance_date: '2026-11-10'
provider_name: Splunk
provider_slug: splunk
slug: splunk-ai-preferences
source_date: '2026-11-10'
source_filename: splunk-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.splunk.com/en_us/legal/terms/terms-of-use.html
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Splunk\naid: splunk\nurl: https://www.splunk.com/en_us/legal/terms/terms-of-use.html\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: You may not use AI Search to develop machine learning models, related technology, or to create any competing\n    products or services.\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: allowed\n  text: As the AI Search services primarily summarize, search and create content from Splunk-originated source documents\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: Use any robot, spider, site\
  \ search/retrieval application or other manual or automatic device to retrieve,\n    index, “scrape,” “data mine” or in any way reproduce or circumvent the navigational structure or presentation\n    of the Site, without Splunk’s express prior, written consent.\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://www.splunk.com\n"
source_yaml_url: https://artifacts.apis.io/splunk/ai-preferences/splunk-ai-preferences.yml
stated_fields:
- train_ai
- ai_use
- agent_actions
summary_line: 3 quoted statements, read from Splunk's own page on 2026-11-10.
synthetic: false
tags:
- Analytics
- Data Analysis
- Logging
- Machine Data
- Monitoring
- Observability
- Platform
- Security
- SIEM
---
