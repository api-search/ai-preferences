---
api_specs:
- filename: twelfth-ai-tasks-api-openapi.yml
  format: yaml
  label: twelfth-ai Tasks API
  slug: twelfth-ai-tasks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/twelfth-ai/openapi/twelfth-ai-tasks-api-openapi.yml
- filename: twelfth-ai-workspace-api-openapi.yml
  format: yaml
  label: twelfth-ai Workspace API
  slug: twelfth-ai-workspace-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/twelfth-ai/openapi/twelfth-ai-workspace-api-openapi.yml
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: (g) scrape, crawl, spider, harvest, mine, index, extract, monitor or copy the Website or Website Content using any robot, bot, scraper, crawler, data mining tool, automated script or similar technology without twelfth AI’s prior written consent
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
    content_signals: true
    llms_txt_url: https://twelfth.ai/llms.txt
    x-probed: https://twelfth.ai
  train_ai:
    stance: prohibited
    text: (i) use the Website or Website Content to train, fine-tune, test, validate or improve any artificial intelligence system, machine learning model or competing technology without twelfth AI’s prior written consent
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: twelfth-ai
provenance_date: '2026-11-10'
provider_name: twelfth-ai
provider_slug: twelfth-ai
slug: twelfth-ai-ai-preferences
source_date: '2026-11-10'
source_filename: twelfth-ai-ai-preferences.yml
source_heading: AI Preferences
source_page: https://twelfth.ai/legals/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: twelfth-ai\naid: twelfth-ai\nurl: https://twelfth.ai/legals/terms\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: (i) use the Website or Website Content to train, fine-tune, test, validate or improve any artificial intelligence\n    system, machine learning model or competing technology without twelfth AI’s prior written consent\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: (g) scrape, crawl, spider, harvest, mine, index, extract, monitor or copy\
  \ the Website or Website Content\n    using any robot, bot, scraper, crawler, data mining tool, automated script or similar technology without twelfth\n    AI’s prior written consent\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: true\n  ai_txt_url: null\n  llms_txt_url: https://twelfth.ai/llms.txt\n  x-probed: https://twelfth.ai\n"
source_yaml_url: https://artifacts.apis.io/twelfth-ai/ai-preferences/twelfth-ai-ai-preferences.yml
stated_fields:
- train_ai
- agent_actions
summary_line: 2 quoted statements, read from twelfth-ai's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Retail
- Commerce
- Artificial Intelligence
- Workspace
---
