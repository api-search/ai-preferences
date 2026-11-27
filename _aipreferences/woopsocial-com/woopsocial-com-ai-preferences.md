---
api_specs:
- filename: woopsocial-com-openapi-openapi.yml
  format: yaml
  label: woopsocial-com Openapi API
  slug: woopsocial-com-openapi-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/woopsocial-com/openapi/_original/woopsocial-com-openapi-openapi.yml
- filename: woopsocial-com-out-openapi-openapi.yml
  format: yaml
  label: woopsocial-com Out.Openapi API
  slug: woopsocial-com-out-openapi-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/woopsocial-com/openapi/_original/woopsocial-com-out-openapi-openapi.yml
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: Do not scrape, overload, or interfere with the stability of our services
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
    llms_txt_url: https://woopsocial.com/llms.txt
    x-probed: https://woopsocial.com
  train_ai:
    stance: prohibited
    text: We won't use your content for anything other than providing our service
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: woopsocial-com
provenance_date: '2026-11-10'
provider_name: woopsocial-com
provider_slug: woopsocial-com
slug: woopsocial-com-ai-preferences
source_date: '2026-11-10'
source_filename: woopsocial-com-ai-preferences.yml
source_heading: AI Preferences
source_page: https://woopsocial.com/terms-of-service
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: woopsocial-com\naid: woopsocial-com\nurl: https://woopsocial.com/terms-of-service\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: We won't use your content for anything other than providing our service\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: Do not scrape, overload, or interfere with the stability of our services\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url:\
  \ null\n  llms_txt_url: https://woopsocial.com/llms.txt\n  x-probed: https://woopsocial.com\n"
source_yaml_url: https://artifacts.apis.io/woopsocial-com/ai-preferences/woopsocial-com-ai-preferences.yml
stated_fields:
- train_ai
- agent_actions
summary_line: 2 quoted statements, read from woopsocial-com's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Social Media
- MCP
- AI Agents
---
