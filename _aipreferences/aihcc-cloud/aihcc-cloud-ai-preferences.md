---
api_specs:
- filename: aihcc-cloud-openapi-generated.yml
  format: yaml
  label: AIHCC API
  slug: aihcc-cloud-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aihcc-cloud/openapi/_ae-authored/aihcc-cloud-openapi-generated.yml
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: 不得对本服务进行反向工程、抓爬接口、绕过额度限制，或进行影响服务稳定性的攻击与压力测试。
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
    llms_txt_url: https://aihcc.cloud/llms.txt
    x-probed: https://aihcc.cloud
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
name: AIHCC
provenance_date: '2026-11-09'
provider_name: AIHCC
provider_slug: aihcc-cloud
slug: aihcc-cloud-ai-preferences
source_date: '2026-11-09'
source_filename: aihcc-cloud-ai-preferences.yml
source_heading: AI Preferences
source_page: https://aihcc.cloud/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: AIHCC\naid: aihcc-cloud\nurl: https://aihcc.cloud/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: 不得对本服务进行反向工程、抓爬接口、绕过额度限制，或进行影响服务稳定性的攻击与压力测试。\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://aihcc.cloud/llms.txt\n  x-probed: https://aihcc.cloud\n"
source_yaml_url: https://artifacts.apis.io/aihcc-cloud/ai-preferences/aihcc-cloud-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from AIHCC's own page on 2026-11-09.
synthetic: false
tags:
- AI Safety
- Agent Tools
- Hallucination Detection
- Prompt Injection
- Chinese
---
