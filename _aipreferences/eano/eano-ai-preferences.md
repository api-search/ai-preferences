---
api_specs:
- filename: eano-openapi-generated.yml
  format: yaml
  label: Eano API
  slug: eano-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/eano/openapi/_ae-authored/eano-openapi-generated.yml
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: use any software, devices, scripts, crawlers, robots, or other automated processes to copy, scrape, or systematically acquire any content contained within the Solution without the express written consent of Eano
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
    llms_txt_url: https://www.eano.com/llms.txt
    x-probed: https://www.eano.com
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
name: Eano
provenance_date: '2026-11-09'
provider_name: Eano
provider_slug: eano
slug: eano-ai-preferences
source_date: '2026-11-09'
source_filename: eano-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.eano.com/terms-and-conditions
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Eano\naid: eano\nurl: https://www.eano.com/terms-and-conditions\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\n  truncated: true\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: use any software, devices, scripts, crawlers, robots, or other automated processes to copy, scrape, or systematically\n    acquire any content contained within the Solution without the express written consent of Eano\nagent_purchases:\n  stance: unstated\n  text: null\n\
  signals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://www.eano.com/llms.txt\n  x-probed: https://www.eano.com\n"
source_yaml_url: https://artifacts.apis.io/eano/ai-preferences/eano-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from Eano's own page on 2026-11-09.
synthetic: false
tags:
- Construction
- Software-as-a-Service
- Project Management
- Artificial Intelligence
- Residential
---
