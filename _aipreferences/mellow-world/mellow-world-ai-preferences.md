---
api_specs:
- filename: mellow-world-openapi-generated.yml
  format: yaml
  label: mellow-world API
  slug: mellow-world-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mellow-world/openapi/_ae-authored/mellow-world-openapi-generated.yml
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: collect the service’s content or data by automated means such as bots, scraping or crawling
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: conditional
    text: Search engines and AI assistants may read and cite the public pages as robots.txt allows
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: https://www.mellow.world/llms.txt
    x-probed: https://mellow.world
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
name: mellow-world
provenance_date: '2026-11-10'
provider_name: mellow-world
provider_slug: mellow-world
slug: mellow-world-ai-preferences
source_date: '2026-11-10'
source_filename: mellow-world-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.mellow.world/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: mellow-world\naid: mellow-world\nurl: https://www.mellow.world/terms\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: conditional\n  text: Search engines and AI assistants may read and cite the public pages as robots.txt allows\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: collect the service’s content or data by automated means such as bots, scraping or crawling\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals:\
  \ false\n  ai_txt_url: null\n  llms_txt_url: https://www.mellow.world/llms.txt\n  x-probed: https://mellow.world\n"
source_yaml_url: https://artifacts.apis.io/mellow-world/ai-preferences/mellow-world-ai-preferences.yml
stated_fields:
- ai_use
- agent_actions
summary_line: 2 quoted statements, read from mellow-world's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Social Media
- Marketing
- Scheduling
- Content Creation
- Software-as-a-Service
---
