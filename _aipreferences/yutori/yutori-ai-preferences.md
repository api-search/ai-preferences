---
api_specs:
- filename: yutori-browsing-api-openapi.yml
  format: yaml
  label: Yutori Browsing API
  slug: yutori-browsing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/yutori/openapi/yutori-browsing-api-openapi.yml
- filename: yutori-chat-completions-api-openapi.yml
  format: yaml
  label: Yutori Chat Completions API
  slug: yutori-chat-completions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/yutori/openapi/yutori-chat-completions-api-openapi.yml
- filename: yutori-health-api-openapi.yml
  format: yaml
  label: Yutori Health API
  slug: yutori-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/yutori/openapi/yutori-health-api-openapi.yml
- filename: yutori-research-api-openapi.yml
  format: yaml
  label: Yutori Research API
  slug: yutori-research-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/yutori/openapi/yutori-research-api-openapi.yml
- filename: yutori-scouting-api-openapi.yml
  format: yaml
  label: Yutori Scouting API
  slug: yutori-scouting-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/yutori/openapi/yutori-scouting-api-openapi.yml
claim_count: 3
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: you will not access the Services through automated or non-human means, whether through a bot, script or otherwise
  agent_onboarding:
    stance: prohibited
    text: creating user accounts by automated means or under false pretenses.
  agent_purchases:
    stance: prohibited
    text: Use a buying agent or purchasing agent to make purchases on the Services.
  ai_use:
    stance: unstated
    text: null
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: true
    llms_txt_url: https://yutori.com/llms.txt
    x-probed: https://yutori.com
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
name: Yutori
provenance_date: '2026-11-10'
provider_name: Yutori
provider_slug: yutori
slug: yutori-ai-preferences
source_date: '2026-11-10'
source_filename: yutori-ai-preferences.yml
source_heading: AI Preferences
source_page: https://yutori.com/tos
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Yutori\naid: yutori\nurl: https://yutori.com/tos\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: prohibited\n  text: creating user accounts by automated means or under false pretenses.\nagent_actions:\n  stance: prohibited\n  text: you will not access the Services through automated or non-human means, whether through a bot, script or\n    otherwise\nagent_purchases:\n  stance: prohibited\n  text: Use a buying agent or purchasing agent to make purchases on the Services.\n\
  signals:\n  aipref_header: false\n  content_signals: true\n  ai_txt_url: null\n  llms_txt_url: https://yutori.com/llms.txt\n  x-probed: https://yutori.com\n"
source_yaml_url: https://artifacts.apis.io/yutori/ai-preferences/yutori-ai-preferences.yml
stated_fields:
- agent_onboarding
- agent_actions
- agent_purchases
summary_line: 3 quoted statements, read from Yutori's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Artificial Intelligence
- Agents
- Browser Automation
- Web Monitoring
- Research
- MCP
- LLM
- Foundation Models
---
