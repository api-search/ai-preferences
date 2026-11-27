---
api_specs:
- filename: cuein-answers-api-openapi.yml
  format: yaml
  label: Cuein Answers API
  slug: cuein-answers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cuein/openapi/cuein-answers-api-openapi.yml
- filename: cuein-conversations-api-openapi.yml
  format: yaml
  label: Cuein Conversations API
  slug: cuein-conversations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cuein/openapi/cuein-conversations-api-openapi.yml
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: In connection with your use of the Service you will not engage in or use any data mining, robots, scraping or similar data gathering or extraction methods.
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
    x-probed: https://cuein.ai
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
name: Cuein
provenance_date: '2026-11-09'
provider_name: Cuein
provider_slug: cuein
slug: cuein-ai-preferences
source_date: '2026-11-09'
source_filename: cuein-ai-preferences.yml
source_heading: AI Preferences
source_page: https://cuein.ai/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Cuein\naid: cuein\nurl: https://cuein.ai/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: In connection with your use of the Service you will not engage in or use any data mining, robots, scraping\n    or similar data gathering or extraction methods.\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url:\
  \ null\n  x-probed: https://cuein.ai\n"
source_yaml_url: https://artifacts.apis.io/cuein/ai-preferences/cuein-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from Cuein's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Customer Experience
- Customer Service
- Conversation Intelligence
- Generative AI
- Insights
- Knowledge Base
- Contact Center
---
