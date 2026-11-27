---
api_specs:
- filename: lamatic-openapi-generated.yml
  format: yaml
  label: Lamatic API
  slug: lamatic-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lamatic/openapi/_ae-authored/lamatic-openapi-generated.yml
claim_count: 3
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: Except as may be the result of standard search engine or Internet browser usage, use, launch, develop, or distribute any automated system, including without limitation, any spider, robot, cheat utility, scraper, or offline reader that accesses the Services
  agent_onboarding:
    stance: prohibited
    text: creating user accounts by automated means or under false pretenses
  agent_purchases:
    stance: prohibited
    text: Use a buying agent or purchasing agent to make purchases on the Services.
  ai_use:
    stance: unstated
    text: null
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: https://lamatic.ai/llms.txt
    x-probed: https://lamatic.ai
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
name: Lamatic
provenance_date: '2026-11-09'
provider_name: Lamatic
provider_slug: lamatic
slug: lamatic-ai-preferences
source_date: '2026-11-09'
source_filename: lamatic-ai-preferences.yml
source_heading: AI Preferences
source_page: https://lamatic.ai/docs/legal/terms-of-service
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Lamatic\naid: lamatic\nurl: https://lamatic.ai/docs/legal/terms-of-service\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: prohibited\n  text: creating user accounts by automated means or under false pretenses\nagent_actions:\n  stance: prohibited\n  text: Except as may be the result of standard search engine or Internet browser usage, use, launch, develop, or\n    distribute any automated system, including without limitation, any spider, robot, cheat utility, scraper,\
  \ or\n    offline reader that accesses the Services\nagent_purchases:\n  stance: prohibited\n  text: Use a buying agent or purchasing agent to make purchases on the Services.\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://lamatic.ai/llms.txt\n  x-probed: https://lamatic.ai\n"
source_yaml_url: https://artifacts.apis.io/lamatic/ai-preferences/lamatic-ai-preferences.yml
stated_fields:
- agent_onboarding
- agent_actions
- agent_purchases
summary_line: 3 quoted statements, read from Lamatic's own page on 2026-11-09.
synthetic: false
tags:
- AI Middleware
- Generative AI
- Serverless deployment
- Integration
- Software-as-a-Service
- Enterprise
- Agency
---
