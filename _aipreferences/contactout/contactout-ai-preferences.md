---
api_specs:
- filename: contactout-api-usage-stats-api-openapi.yml
  format: yaml
  label: ContactOut API Usage Stats API
  slug: contactout-api-usage-stats-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/contactout/openapi/contactout-api-usage-stats-api-openapi.yml
- filename: contactout-campaigns-api-api-openapi.yml
  format: yaml
  label: ContactOut Campaigns API
  slug: contactout-campaigns-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/contactout/openapi/contactout-campaigns-api-api-openapi.yml
- filename: contactout-company-information-from-domains-api-openapi.yml
  format: yaml
  label: ContactOut Company information from domains API
  slug: contactout-company-information-from-domains-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/contactout/openapi/contactout-company-information-from-domains-api-openapi.yml
- filename: contactout-company-search-api-api-openapi.yml
  format: yaml
  label: ContactOut Company Search API
  slug: contactout-company-search-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/contactout/openapi/contactout-company-search-api-api-openapi.yml
- filename: contactout-contact-checker-api-api-openapi.yml
  format: yaml
  label: ContactOut Contact Checker API
  slug: contactout-contact-checker-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/contactout/openapi/contactout-contact-checker-api-api-openapi.yml
- filename: contactout-contact-info-api-bulk-api-openapi.yml
  format: yaml
  label: ContactOut Contact Info API - Bulk API
  slug: contactout-contact-info-api-bulk-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/contactout/openapi/contactout-contact-info-api-bulk-api-openapi.yml
- filename: contactout-contact-info-api-single-api-openapi.yml
  format: yaml
  label: ContactOut Contact Info API - Single API
  slug: contactout-contact-info-api-single-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/contactout/openapi/contactout-contact-info-api-single-api-openapi.yml
- filename: contactout-decision-makers-api-api-openapi.yml
  format: yaml
  label: ContactOut Decision Makers API
  slug: contactout-decision-makers-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/contactout/openapi/contactout-decision-makers-api-api-openapi.yml
- filename: contactout-email-to-linkedin-api-api-openapi.yml
  format: yaml
  label: ContactOut Email to LinkedIn API
  slug: contactout-email-to-linkedin-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/contactout/openapi/contactout-email-to-linkedin-api-api-openapi.yml
- filename: contactout-email-verifier-api-api-openapi.yml
  format: yaml
  label: ContactOut Email Verifier API
  slug: contactout-email-verifier-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/contactout/openapi/contactout-email-verifier-api-api-openapi.yml
- filename: contactout-hashed-email-api-api-openapi.yml
  format: yaml
  label: ContactOut Hashed Email API
  slug: contactout-hashed-email-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/contactout/openapi/contactout-hashed-email-api-api-openapi.yml
- filename: contactout-linkedin-profile-api-api-openapi.yml
  format: yaml
  label: ContactOut LinkedIn Profile API
  slug: contactout-linkedin-profile-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/contactout/openapi/contactout-linkedin-profile-api-api-openapi.yml
- filename: contactout-people-count-api-api-openapi.yml
  format: yaml
  label: ContactOut People Count API
  slug: contactout-people-count-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/contactout/openapi/contactout-people-count-api-api-openapi.yml
- filename: contactout-people-enrich-api-api-openapi.yml
  format: yaml
  label: ContactOut People Enrich API
  slug: contactout-people-enrich-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/contactout/openapi/contactout-people-enrich-api-api-openapi.yml
- filename: contactout-people-search-api-api-openapi.yml
  format: yaml
  label: ContactOut People Search API
  slug: contactout-people-search-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/contactout/openapi/contactout-people-search-api-api-openapi.yml
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: use any means of automated data collection (“scraping”) or indexing (“crawling”), including by use of data mining tools, scripts, repeated data requests, automated systems (“robots”)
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
    llms_txt_url: https://contactout.com/llms.txt
    x-probed: https://contactout.com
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
name: ContactOut
provenance_date: '2026-11-09'
provider_name: ContactOut
provider_slug: contactout
slug: contactout-ai-preferences
source_date: '2026-11-09'
source_filename: contactout-ai-preferences.yml
source_heading: AI Preferences
source_page: https://contactout.com/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: ContactOut\naid: contactout\nurl: https://contactout.com/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: use any means of automated data collection (“scraping”) or indexing (“crawling”), including by use of data\n    mining tools, scripts, repeated data requests, automated systems (“robots”)\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals:\
  \ false\n  ai_txt_url: null\n  llms_txt_url: https://contactout.com/llms.txt\n  x-probed: https://contactout.com\n"
source_yaml_url: https://artifacts.apis.io/contactout/ai-preferences/contactout-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from ContactOut's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Contact Data
- Email Finder
- Data Enrichment
- People Search
- Company Search
- Email Verification
- Sales Intelligence
- Recruiting
- B2B Data
---
