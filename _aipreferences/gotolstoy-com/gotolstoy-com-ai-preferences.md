---
api_specs:
- filename: gotolstoy-com-ai-tools-api-openapi.yml
  format: yaml
  label: gotolstoy-com AI Tools API
  slug: gotolstoy-com-ai-tools-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gotolstoy-com/openapi/gotolstoy-com-ai-tools-api-openapi.yml
- filename: gotolstoy-com-products-api-openapi.yml
  format: yaml
  label: gotolstoy-com Products API
  slug: gotolstoy-com-products-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gotolstoy-com/openapi/gotolstoy-com-products-api-openapi.yml
- filename: gotolstoy-com-stores-api-openapi.yml
  format: yaml
  label: gotolstoy-com Stores API
  slug: gotolstoy-com-stores-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gotolstoy-com/openapi/gotolstoy-com-stores-api-openapi.yml
- filename: gotolstoy-com-studio-api-openapi.yml
  format: yaml
  label: gotolstoy-com Studio API
  slug: gotolstoy-com-studio-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gotolstoy-com/openapi/gotolstoy-com-studio-api-openapi.yml
- filename: gotolstoy-com-video-api-openapi.yml
  format: yaml
  label: gotolstoy-com Video API
  slug: gotolstoy-com-video-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gotolstoy-com/openapi/gotolstoy-com-video-api-openapi.yml
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: use or launch any automated system (including without limitation, "robots" and "spiders") to access the Site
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
    llms_txt_url: https://www.gotolstoy.com/llms.txt
    x-probed: https://gotolstoy.com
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
name: gotolstoy-com
provenance_date: '2026-11-09'
provider_name: gotolstoy-com
provider_slug: gotolstoy-com
slug: gotolstoy-com-ai-preferences
source_date: '2026-11-09'
source_filename: gotolstoy-com-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.gotolstoy.com/terms-of-use
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: gotolstoy-com\naid: gotolstoy-com\nurl: https://www.gotolstoy.com/terms-of-use\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: use or launch any automated system (including without limitation, \"robots\" and \"spiders\") to access the\n    Site\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://www.gotolstoy.com/llms.txt\n\
  \  x-probed: https://gotolstoy.com\n"
source_yaml_url: https://artifacts.apis.io/gotolstoy-com/ai-preferences/gotolstoy-com-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from gotolstoy-com's own page on 2026-11-09.
synthetic: false
tags:
- Artificial Intelligence
- E-Commerce
- Platform
- Automation
- Marketing
---
