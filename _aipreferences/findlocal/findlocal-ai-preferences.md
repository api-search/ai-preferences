---
api_specs:
- filename: findlocal-events-api-openapi.yml
  format: yaml
  label: FindLocal Events API
  slug: findlocal-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/findlocal/openapi/findlocal-events-api-openapi.yml
- filename: findlocal-venues-api-openapi.yml
  format: yaml
  label: FindLocal Venues API
  slug: findlocal-venues-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/findlocal/openapi/findlocal-venues-api-openapi.yml
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: conditional
    text: Use automated means (bots, scrapers, crawlers) to collect data from the Service beyond what our robots.txt permits, without our written permission.
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: allowed
    text: You may display, filter and combine the data in your own apps, sites and agents.
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: https://findlocal.community/llms.txt
    x-probed: https://findlocal.community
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
name: FindLocal
provenance_date: '2026-11-09'
provider_name: FindLocal
provider_slug: findlocal
slug: findlocal-ai-preferences
source_date: '2026-11-09'
source_filename: findlocal-ai-preferences.yml
source_heading: AI Preferences
source_page: https://findlocal.community/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: FindLocal\naid: findlocal\nurl: https://findlocal.community/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: allowed\n  text: You may display, filter and combine the data in your own apps, sites and agents.\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: conditional\n  text: Use automated means (bots, scrapers, crawlers) to collect data from the Service beyond what our robots.txt\n    permits, without our written permission.\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n\
  \  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://findlocal.community/llms.txt\n  x-probed: https://findlocal.community\n"
source_yaml_url: https://artifacts.apis.io/findlocal/ai-preferences/findlocal-ai-preferences.yml
stated_fields:
- ai_use
- agent_actions
summary_line: 2 quoted statements, read from FindLocal's own page on 2026-11-09.
synthetic: false
tags:
- Event
- Hyperlocal
- Community
- Data
- Open Data
---
