---
api_specs:
- filename: eanovation-openapi-generated.yml
  format: yaml
  label: Eanovation API
  slug: eanovation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/eanovation/openapi/_ae-authored/eanovation-openapi-generated.yml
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
name: Eanovation
provenance_date: '2026-11-09'
provider_name: Eanovation
provider_slug: eanovation
slug: eanovation-ai-preferences
source_date: '2026-11-09'
source_filename: eanovation-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.eano.com/terms-and-conditions
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Eanovation\naid: eanovation\nurl: https://www.eano.com/terms-and-conditions\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\n  truncated: true\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: use any software, devices, scripts, crawlers, robots, or other automated processes to copy, scrape, or systematically\n    acquire any content contained within the Solution without the express written consent of Eano\nagent_purchases:\n  stance: unstated\n\
  \  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://www.eano.com/llms.txt\n  x-probed: https://www.eano.com\n"
source_yaml_url: https://artifacts.apis.io/eanovation/ai-preferences/eanovation-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from Eanovation's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Technology
- Data Analytics
- Digital Transformation
---
