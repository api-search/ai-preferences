---
api_specs:
- filename: karakeep-openapi-generated.yml
  format: yaml
  label: Karakeep API
  slug: karakeep-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/karakeep/openapi/_ae-authored/karakeep-openapi-generated.yml
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: Use automated tools to scrape, crawl, or extract data from the Service beyond what is provided through our API.
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: conditional
    text: The Service uses automated systems, including third-party artificial intelligence providers, to process Your Content for features such as automatic tagging and summarization.
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: https://karakeep.com/llms.txt
    x-probed: https://karakeep.com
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
name: Karakeep
provenance_date: '2026-11-09'
provider_name: Karakeep
provider_slug: karakeep
slug: karakeep-ai-preferences
source_date: '2026-11-09'
source_filename: karakeep-ai-preferences.yml
source_heading: AI Preferences
source_page: https://karakeep.com/terms/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Karakeep\naid: karakeep\nurl: https://karakeep.com/terms/\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: conditional\n  text: The Service uses automated systems, including third-party artificial intelligence providers, to process\n    Your Content for features such as automatic tagging and summarization.\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: Use automated tools to scrape, crawl, or extract data from the Service beyond what is provided through our\n    API.\n\
  agent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://karakeep.com/llms.txt\n  x-probed: https://karakeep.com\n"
source_yaml_url: https://artifacts.apis.io/karakeep/ai-preferences/karakeep-ai-preferences.yml
stated_fields:
- ai_use
- agent_actions
summary_line: 2 quoted statements, read from Karakeep's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Bookmarking
- Artificial Intelligence
- Collaboration
- Open Source
---
