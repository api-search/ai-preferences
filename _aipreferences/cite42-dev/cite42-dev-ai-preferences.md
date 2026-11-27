---
api_specs:
- filename: cite42-dev-openapi-generated.yml
  format: yaml
  label: cite42-dev API
  slug: cite42-dev-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cite42-dev/openapi/_ae-authored/cite42-dev-openapi-generated.yml
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: conditional
    text: Interfere with or disrupt the integrity or performance of the Service, including by submitting requests at a rate or pattern that is abusive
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
    llms_txt_url: https://www.cite42.dev/llms.txt
    x-probed: https://cite42.dev
  train_ai:
    stance: prohibited
    text: Use the Service to develop, train, fine-tune, evaluate, or benchmark any competing AI search visibility API, AI search visibility MCP server, or substantially similar aggregator product.
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: cite42-dev
provenance_date: '2026-11-09'
provider_name: cite42-dev
provider_slug: cite42-dev
slug: cite42-dev-ai-preferences
source_date: '2026-11-09'
source_filename: cite42-dev-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.cite42.dev/terms-of-service
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: cite42-dev\naid: cite42-dev\nurl: https://www.cite42.dev/terms-of-service\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: Use the Service to develop, train, fine-tune, evaluate, or benchmark any competing AI search visibility\n    API, AI search visibility MCP server, or substantially similar aggregator product.\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: conditional\n  text: Interfere with or disrupt the integrity or performance of the Service, including by submitting\
  \ requests\n    at a rate or pattern that is abusive\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://www.cite42.dev/llms.txt\n  x-probed: https://cite42.dev\n"
source_yaml_url: https://artifacts.apis.io/cite42-dev/ai-preferences/cite42-dev-ai-preferences.yml
stated_fields:
- train_ai
- agent_actions
summary_line: 2 quoted statements, read from cite42-dev's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Artificial Intelligence
- SEO
- MCP
- Data
- Visibility
---
