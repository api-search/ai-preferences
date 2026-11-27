---
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: conditional
    text: MCP clients can inspect usage and logs and change routers and limits when authorized.
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: allowed
    text: ZRouter routes supported requests to configured AI models and providers.
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: https://zrouter.si/llms.txt
    x-probed: https://zrouter.si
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
name: zrouter-si
provenance_date: '2026-11-10'
provider_name: zrouter-si
provider_slug: zrouter-si
slug: zrouter-si-ai-preferences
source_date: '2026-11-10'
source_filename: zrouter-si-ai-preferences.yml
source_heading: AI Preferences
source_page: https://zrouter.si/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: zrouter-si\naid: zrouter-si\nurl: https://zrouter.si/terms\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: allowed\n  text: ZRouter routes supported requests to configured AI models and providers.\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: conditional\n  text: MCP clients can inspect usage and logs and change routers and limits when authorized.\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url:\
  \ https://zrouter.si/llms.txt\n  x-probed: https://zrouter.si\n"
source_yaml_url: https://artifacts.apis.io/zrouter-si/ai-preferences/zrouter-si-ai-preferences.yml
stated_fields:
- ai_use
- agent_actions
summary_line: 2 quoted statements, read from zrouter-si's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Artificial Intelligence
- API Gateway
- OpenAI-Compatible
- Multi-Model
---
