---
api_specs:
- filename: usewarble-openapi-generated.yml
  format: yaml
  label: Warble API
  slug: usewarble-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/usewarble/openapi/_ae-authored/usewarble-openapi-generated.yml
claim_count: 4
description: ''
doc:
  agent_actions:
    stance: conditional
    text: Access the service by automated means, such as scraping, other than through the API and app connections we provide.
  agent_onboarding:
    stance: conditional
    text: If you create an API key, or connect an app or AI agent to your account, everything it does is treated as done by you — including anything it publishes.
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
    llms_txt_url: https://usewarble.com/llms.txt
    x-probed: https://usewarble.com
  train_ai:
    stance: prohibited
    text: We do not train our own AI models on your content.
  train_genai:
    stance: prohibited
    text: We do not train our own AI models on your content.
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Warble
provenance_date: '2026-11-10'
provider_name: Warble
provider_slug: usewarble
slug: usewarble-ai-preferences
source_date: '2026-11-10'
source_filename: usewarble-ai-preferences.yml
source_heading: AI Preferences
source_page: https://usewarble.com/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Warble\naid: usewarble\nurl: https://usewarble.com/terms\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: We do not train our own AI models on your content.\ntrain_genai:\n  stance: prohibited\n  text: We do not train our own AI models on your content.\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: conditional\n  text: If you create an API key, or connect an app or AI agent to your account, everything it does is treated as\n    done by you — including anything it publishes.\nagent_actions:\n  stance: conditional\n  text: Access the service by automated means, such\
  \ as scraping, other than through the API and app connections\n    we provide.\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: true\n  ai_txt_url: null\n  llms_txt_url: https://usewarble.com/llms.txt\n  x-probed: https://usewarble.com\n"
source_yaml_url: https://artifacts.apis.io/usewarble/ai-preferences/usewarble-ai-preferences.yml
stated_fields:
- train_ai
- train_genai
- agent_onboarding
- agent_actions
summary_line: 4 quoted statements, read from Warble's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Artificial Intelligence
- Social Media
- Small Business
- Automation
---
