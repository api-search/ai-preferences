---
api_specs:
- filename: everygen-ai-com-openapi-generated.yml
  format: yaml
  label: EveryGen Automation API
  slug: everygen-ai-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/everygen-ai-com/openapi/_ae-authored/everygen-ai-com-openapi-generated.yml
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: unstated
    text: null
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: allowed
    text: You authorize us to store and process your inputs and outputs, and send necessary material to service providers, to deliver your requests, maintain your projects, and handle support or safety issues.
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: https://everygen-ai.com/llms.txt
    x-probed: https://everygen-ai.com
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
name: EveryGen AI
provenance_date: '2026-11-09'
provider_name: EveryGen AI
provider_slug: everygen-ai-com
slug: everygen-ai-com-ai-preferences
source_date: '2026-11-09'
source_filename: everygen-ai-com-ai-preferences.yml
source_heading: AI Preferences
source_page: https://everygen-ai.com/terms-of-service
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: EveryGen AI\naid: everygen-ai-com\nurl: https://everygen-ai.com/terms-of-service\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: allowed\n  text: You authorize us to store and process your inputs and outputs, and send necessary material to service providers,\n    to deliver your requests, maintain your projects, and handle support or safety issues.\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: unstated\n  text: null\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header:\
  \ false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://everygen-ai.com/llms.txt\n  x-probed: https://everygen-ai.com\n"
source_yaml_url: https://artifacts.apis.io/everygen-ai-com/ai-preferences/everygen-ai-com-ai-preferences.yml
stated_fields:
- ai_use
summary_line: 1 quoted statement, read from EveryGen AI's own page on 2026-11-09.
synthetic: false
tags:
- Artificial Intelligence
- Video Generation
- Image Generation
- Audio Generation
- Creative Studio
- Machine Learning
---
