---
api_specs:
- filename: openapi.yaml
  format: yaml
  label: Letterboxd API
  slug: letterboxd-api
  spec_type: OpenAPI
  url: https://api-docs.letterboxd.com/
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: Except as explicitly authorized in these Terms, you must not employ any robot, spider, scraper, deep-link, or other automated data gathering or extraction tool, program, or algorithm to access, acquire, copy, or monitor any portion of the Service.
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
    x-probed: https://letterboxd.com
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
name: Letterboxd
provenance_date: '2026-11-09'
provider_name: Letterboxd
provider_slug: letterboxd
slug: letterboxd-ai-preferences
source_date: '2026-11-09'
source_filename: letterboxd-ai-preferences.yml
source_heading: AI Preferences
source_page: https://letterboxd.com/legal/terms-of-use/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Letterboxd\naid: letterboxd\nurl: https://letterboxd.com/legal/terms-of-use/\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\n  truncated: true\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: Except as explicitly authorized in these Terms, you must not employ any robot, spider, scraper, deep-link,\n    or other automated data gathering or extraction tool, program, or algorithm to access, acquire, copy, or monitor\n    any portion of the Service.\n\
  agent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://letterboxd.com\n"
source_yaml_url: https://artifacts.apis.io/letterboxd/ai-preferences/letterboxd-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from Letterboxd's own page on 2026-11-09.
synthetic: false
tags:
- Film
- Movies
- Social
- Reviews
- Watchlist
- Ratings
- Diary
- Film Festival
- Entertainment
---
