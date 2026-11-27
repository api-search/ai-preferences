---
api_specs:
- filename: housingfeed-com-sample-api-openapi.yml
  format: yaml
  label: housingfeed-com Sample API
  slug: housingfeed-com-sample-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/housingfeed-com/openapi/housingfeed-com-sample-api-openapi.yml
claim_count: 3
description: ''
doc:
  agent_actions:
    stance: allowed
    text: you may query the API from an automated agent on your behalf.
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: conditional
    text: You may use Data API output to build and run your own internal tools, including retrieval systems, evaluation sets and benchmarks
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: https://housingfeed.com/llms.txt
    x-probed: https://housingfeed.com
  train_ai:
    stance: prohibited
    text: You may not use the data to train or fine-tune machine-learning models
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: housingfeed-com
provenance_date: '2026-11-09'
provider_name: housingfeed-com
provider_slug: housingfeed-com
slug: housingfeed-com-ai-preferences
source_date: '2026-11-09'
source_filename: housingfeed-com-ai-preferences.yml
source_heading: AI Preferences
source_page: https://housingfeed.com/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: housingfeed-com\naid: housingfeed-com\nurl: https://housingfeed.com/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: You may not use the data to train or fine-tune machine-learning models\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: conditional\n  text: You may use Data API output to build and run your own internal tools, including retrieval systems, evaluation\n    sets and benchmarks\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: allowed\n  text: you may query the API from an automated agent on your behalf.\nagent_purchases:\n\
  \  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://housingfeed.com/llms.txt\n  x-probed: https://housingfeed.com\n"
source_yaml_url: https://artifacts.apis.io/housingfeed-com/ai-preferences/housingfeed-com-ai-preferences.yml
stated_fields:
- train_ai
- ai_use
- agent_actions
summary_line: 3 quoted statements, read from housingfeed-com's own page on 2026-11-09.
synthetic: false
tags:
- Real Estate
- Rentals
- Data API
- US
- Listings
---
