---
api_specs:
- filename: charter-boats-openapi-generated.yml
  format: yaml
  label: Charter Boats API
  slug: charter-boats-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/charter-boats/openapi/_ae-authored/charter-boats-openapi-generated.yml
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: conditional
    text: Scrape, crawl, or collect data without permission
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
    llms_txt_url: https://charter.boats/llms.txt
    x-probed: https://charter.boats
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
name: Charter Boats
provenance_date: '2026-11-09'
provider_name: Charter Boats
provider_slug: charter-boats
slug: charter-boats-ai-preferences
source_date: '2026-11-09'
source_filename: charter-boats-ai-preferences.yml
source_heading: AI Preferences
source_page: https://charter.boats/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Charter Boats\naid: charter-boats\nurl: https://charter.boats/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: conditional\n  text: Scrape, crawl, or collect data without permission\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://charter.boats/llms.txt\n  x-probed: https://charter.boats\n"
source_yaml_url: https://artifacts.apis.io/charter-boats/ai-preferences/charter-boats-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from Charter Boats's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Sailing
- Charter
- Boats
- Travel
---
