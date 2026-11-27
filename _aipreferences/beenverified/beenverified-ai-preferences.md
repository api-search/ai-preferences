---
api_specs:
- filename: beenverified-append-api-openapi.yml
  format: yaml
  label: Beenverified Append API
  slug: beenverified-append-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/beenverified/openapi/beenverified-append-api-openapi.yml
- filename: beenverified-append-sandbox-api-openapi.yml
  format: yaml
  label: Beenverified Append Sandbox API
  slug: beenverified-append-sandbox-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/beenverified/openapi/beenverified-append-sandbox-api-openapi.yml
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: Access, retrieve any data from, or otherwise perform any other activities on or through the Site using any type of software or other automated process (e.g., scripts, robots, scrapers, crawlers or spiders);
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
    x-probed: https://www.beenverified.com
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
name: Beenverified
provenance_date: '2026-11-09'
provider_name: Beenverified
provider_slug: beenverified
slug: beenverified-ai-preferences
source_date: '2026-11-09'
source_filename: beenverified-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.beenverified.com/faq/terms-conditions/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Beenverified\naid: beenverified\nurl: https://www.beenverified.com/faq/terms-conditions/\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\n  truncated: true\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: Access, retrieve any data from, or otherwise perform any other activities on or through the Site using any\n    type of software or other automated process (e.g., scripts, robots, scrapers, crawlers or spiders);\nagent_purchases:\n  stance: unstated\n\
  \  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://www.beenverified.com\n"
source_yaml_url: https://artifacts.apis.io/beenverified/ai-preferences/beenverified-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from Beenverified's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Background Checks
- People Search
- Data API
- Consumer Services
---
