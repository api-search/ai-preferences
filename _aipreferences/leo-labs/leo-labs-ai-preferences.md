---
api_specs:
- filename: leo-labs-catalog-api-openapi.yml
  format: yaml
  label: LeoLabs Catalog API
  slug: leo-labs-catalog-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/leo-labs/openapi/leo-labs-catalog-api-openapi.yml
- filename: leo-labs-instruments-api-openapi.yml
  format: yaml
  label: LeoLabs Instruments API
  slug: leo-labs-instruments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/leo-labs/openapi/leo-labs-instruments-api-openapi.yml
claim_count: 3
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: Use any robot, script, scraper, spider or other manual or automated means or process to access, scrape, copy, crawl, collect, monitor, or aggregate the content of the Website or any portion of the Website, without our prior written consent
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
    x-probed: https://www.leolabs.space
  train_ai:
    stance: prohibited
    text: Use the Website, or any content (including without limitation text, images, or animations), data, or other information presented on or available through the Website, to create, train, improve, or test any artificial intelligence, machine learning, or large language model
  train_genai:
    stance: prohibited
    text: to create, train, improve, or test any artificial intelligence, machine learning, or large language model, or any other similar model, algorithm, technology, or system.
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: LeoLabs
provenance_date: '2026-11-09'
provider_name: LeoLabs
provider_slug: leo-labs
slug: leo-labs-ai-preferences
source_date: '2026-11-09'
source_filename: leo-labs-ai-preferences.yml
source_heading: AI Preferences
source_page: https://leolabs.space/terms-of-use/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: LeoLabs\naid: leo-labs\nurl: https://leolabs.space/terms-of-use/\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: Use the Website, or any content (including without limitation text, images, or animations), data, or other\n    information presented on or available through the Website, to create, train, improve, or test any artificial\n    intelligence, machine learning, or large language model\ntrain_genai:\n  stance: prohibited\n  text: to create, train, improve, or test any artificial intelligence, machine learning, or large language model,\n    or any other similar model, algorithm, technology,\
  \ or system.\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: Use any robot, script, scraper, spider or other manual or automated means or process to access, scrape,\n    copy, crawl, collect, monitor, or aggregate the content of the Website or any portion of the Website, without\n    our prior written consent\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://www.leolabs.space\n"
source_yaml_url: https://artifacts.apis.io/leo-labs/ai-preferences/leo-labs-ai-preferences.yml
stated_fields:
- train_ai
- train_genai
- agent_actions
summary_line: 3 quoted statements, read from LeoLabs's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Space
- Satellite
- Space Situational Awareness
- Space Traffic Management
- Orbital Data
- Radar
- Aerospace
- Defense
- Geospatial
---
