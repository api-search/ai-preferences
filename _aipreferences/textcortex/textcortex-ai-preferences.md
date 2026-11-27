---
api_specs:
- filename: textcortex-balance-api-openapi.yml
  format: yaml
  label: Textcortex Balance API
  slug: textcortex-balance-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/textcortex/openapi/textcortex-balance-api-openapi.yml
- filename: textcortex-chat-completions-api-openapi.yml
  format: yaml
  label: Textcortex Chat Completions API
  slug: textcortex-chat-completions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/textcortex/openapi/textcortex-chat-completions-api-openapi.yml
- filename: textcortex-models-api-openapi.yml
  format: yaml
  label: Textcortex Models API
  slug: textcortex-models-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/textcortex/openapi/textcortex-models-api-openapi.yml
- filename: textcortex-responses-api-openapi.yml
  format: yaml
  label: Textcortex Responses API
  slug: textcortex-responses-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/textcortex/openapi/textcortex-responses-api-openapi.yml
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: The Services are intended for direct use by human users only. Any unauthorized automated interactions with the platform, such as through bots, scripts, scrapers or other programmatic access methods are strictly prohibited.
  agent_onboarding:
    stance: prohibited
    text: Accounts registered by "bots" or other automated methods are not permitted.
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
    x-probed: https://www.textcortex.com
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
name: Textcortex
provenance_date: '2026-11-10'
provider_name: Textcortex
provider_slug: textcortex
slug: textcortex-ai-preferences
source_date: '2026-11-10'
source_filename: textcortex-ai-preferences.yml
source_heading: AI Preferences
source_page: https://textcortex.com/terms-of-service
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Textcortex\naid: textcortex\nurl: https://textcortex.com/terms-of-service\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: prohibited\n  text: Accounts registered by \"bots\" or other automated methods are not permitted.\nagent_actions:\n  stance: prohibited\n  text: The Services are intended for direct use by human users only. Any unauthorized automated interactions with\n    the platform, such as through bots, scripts, scrapers or other programmatic access methods\
  \ are strictly prohibited.\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://www.textcortex.com\n"
source_yaml_url: https://artifacts.apis.io/textcortex/ai-preferences/textcortex-ai-preferences.yml
stated_fields:
- agent_onboarding
- agent_actions
summary_line: 2 quoted statements, read from Textcortex's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Artificial Intelligence
- Text Generation
- LLM
- Chat Completions
- OpenAI-Compatible
- Content Generation
- Developer Tools
- Foundation Models
---
