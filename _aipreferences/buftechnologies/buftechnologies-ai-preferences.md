---
api_specs:
- filename: buftechnologies-connectrpc-api-openapi.yml
  format: yaml
  label: Buftechnologies Connectrpc API
  slug: buftechnologies-connectrpc-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/buftechnologies/openapi/buftechnologies-connectrpc-api-openapi.yml
- filename: buftechnologies-foo-api-openapi.yml
  format: yaml
  label: Buftechnologies Foo API
  slug: buftechnologies-foo-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/buftechnologies/openapi/buftechnologies-foo-api-openapi.yml
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: you shall not use any manual or automated software, devices or other processes (including but not limited to spiders, robots, scrapers, crawlers, avatars, data mining tools or the like) to “scrape” or download data from any web pages contained in the Website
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
    x-probed: https://buf.build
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
name: Buftechnologies
provenance_date: '2026-11-09'
provider_name: Buftechnologies
provider_slug: buftechnologies
slug: buftechnologies-ai-preferences
source_date: '2026-11-09'
source_filename: buftechnologies-ai-preferences.yml
source_heading: AI Preferences
source_page: https://buf.build/legal/terms-of-use
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Buftechnologies\naid: buftechnologies\nurl: https://buf.build/legal/terms-of-use\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: you shall not use any manual or automated software, devices or other processes (including but not limited\n    to spiders, robots, scrapers, crawlers, avatars, data mining tools or the like) to “scrape” or download data\n    from any web pages contained in the Website\n\
  agent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://buf.build\n"
source_yaml_url: https://artifacts.apis.io/buftechnologies/ai-preferences/buftechnologies-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from Buftechnologies's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Protobuf
- gRPC
- Developer Tools
---
