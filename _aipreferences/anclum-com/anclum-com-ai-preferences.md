---
api_specs:
- filename: anclum-com-openapi-generated.yml
  format: yaml
  label: Anclum API
  slug: anclum-com-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/anclum-com/openapi/_ae-authored/anclum-com-openapi-generated.yml
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: 不要对本站做高频抓取或攻击性请求；我们会做速率限制。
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
    llms_txt_url: https://anclum.com/llms.txt
    x-probed: https://anclum.com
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
name: Anclum
provenance_date: '2026-11-09'
provider_name: Anclum
provider_slug: anclum-com
slug: anclum-com-ai-preferences
source_date: '2026-11-09'
source_filename: anclum-com-ai-preferences.yml
source_heading: AI Preferences
source_page: https://anclum.com/en/terms/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Anclum\naid: anclum-com\nurl: https://anclum.com/en/terms/\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: 不要对本站做高频抓取或攻击性请求；我们会做速率限制。\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://anclum.com/llms.txt\n  x-probed: https://anclum.com\n"
source_yaml_url: https://artifacts.apis.io/anclum-com/ai-preferences/anclum-com-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from Anclum's own page on 2026-11-09.
synthetic: false
tags:
- MCP
- Artificial Intelligence
- Tools
- Directory
- Open Source
- Community
---
