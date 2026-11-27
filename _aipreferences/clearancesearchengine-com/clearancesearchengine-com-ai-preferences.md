---
api_specs:
- filename: clearancesearchengine-com-openapi-generated.yml
  format: yaml
  label: CASE API
  slug: clearancesearchengine-com-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/clearancesearchengine-com/openapi/_ae-authored/clearancesearchengine-com-openapi-generated.yml
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: conditional
    text: do not bulk-scrape at a rate that degrades it for others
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
    llms_txt_url: https://www.clearancesearchengine.com/llms.txt
    x-probed: https://clearancesearchengine.com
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
name: CASE
provenance_date: '2026-11-09'
provider_name: CASE
provider_slug: clearancesearchengine-com
slug: clearancesearchengine-com-ai-preferences
source_date: '2026-11-09'
source_filename: clearancesearchengine-com-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.clearancesearchengine.com/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: CASE\naid: clearancesearchengine-com\nurl: https://www.clearancesearchengine.com/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: conditional\n  text: do not bulk-scrape at a rate that degrades it for others\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://www.clearancesearchengine.com/llms.txt\n  x-probed:\
  \ https://clearancesearchengine.com\n"
source_yaml_url: https://artifacts.apis.io/clearancesearchengine-com/ai-preferences/clearancesearchengine-com-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from CASE's own page on 2026-11-09.
synthetic: false
tags:
- Security Clearance
- Legal Research
- Knowledge Base
---
