---
api_specs:
- filename: asvaai-com-openapi-generated.yml
  format: yaml
  label: Asva AI API
  slug: asvaai-com-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/asvaai-com/openapi/_ae-authored/asvaai-com-openapi-generated.yml
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: allowed
    text: When you connect Asva AI to an AI assistant such as Claude, ChatGPT, Cursor, or Windsurf via our MCP server, you authorize that assistant to call Asva AI tools on your behalf using an OAuth 2.1 access token scoped to your Account.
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
    content_signals: true
    llms_txt_url: https://asvaai.com/llms.txt
    x-probed: https://asvaai.com
  train_ai:
    stance: conditional
    text: Use the Service to train, fine-tune, or improve a competing AI search or answer-engine product.
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Asva AI
provenance_date: '2026-11-09'
provider_name: Asva AI
provider_slug: asvaai-com
slug: asvaai-com-ai-preferences
source_date: '2026-11-09'
source_filename: asvaai-com-ai-preferences.yml
source_heading: AI Preferences
source_page: https://asvaai.com/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Asva AI\naid: asvaai-com\nurl: https://asvaai.com/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: conditional\n  text: Use the Service to train, fine-tune, or improve a competing AI search or answer-engine product.\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: allowed\n  text: When you connect Asva AI to an AI assistant such as Claude, ChatGPT, Cursor, or Windsurf via our MCP server,\n    you authorize that assistant to call Asva AI tools on your behalf using an OAuth 2.1 access\
  \ token scoped to\n    your Account.\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: true\n  ai_txt_url: null\n  llms_txt_url: https://asvaai.com/llms.txt\n  x-probed: https://asvaai.com\n"
source_yaml_url: https://artifacts.apis.io/asvaai-com/ai-preferences/asvaai-com-ai-preferences.yml
stated_fields:
- train_ai
- agent_actions
summary_line: 2 quoted statements, read from Asva AI's own page on 2026-11-09.
synthetic: false
tags:
- Artificial Intelligence
- Marketing
- SEO
- Brand Monitoring
- Analytics
---
