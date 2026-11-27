---
api_specs:
- filename: stepfun-realtime-asyncapi.yml
  format: yaml
  label: StepFun Realtime API
  slug: realtime-api
  spec_type: AsyncAPI
  url: https://artifacts.apis.io/stepfun/asyncapi/stepfun-realtime-asyncapi.yml
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: 使用任何自动化或编程方法从本平台中提取数据或输出，包括爬虫、抓取、收集或提取数据；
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
    x-probed: https://www.stepfun.com
  train_ai:
    stance: conditional
    text: 未经授权，使用本服务和/或本服务的输出内容来研发与本平台相竞争的模型或服务，包括开发或训练任何人工智能或机器学习算法或模型等；
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: StepFun
provenance_date: '2026-11-10'
provider_name: StepFun
provider_slug: stepfun
slug: stepfun-ai-preferences
source_date: '2026-11-10'
source_filename: stepfun-ai-preferences.yml
source_heading: AI Preferences
source_page: https://platform.stepfun.com/docs/zh/agreement/userservice
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: StepFun\naid: stepfun\nurl: https://platform.stepfun.com/docs/zh/agreement/userservice\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: conditional\n  text: 未经授权，使用本服务和/或本服务的输出内容来研发与本平台相竞争的模型或服务，包括开发或训练任何人工智能或机器学习算法或模型等；\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: 使用任何自动化或编程方法从本平台中提取数据或输出，包括爬虫、抓取、收集或提取数据；\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed:\
  \ https://www.stepfun.com\n"
source_yaml_url: https://artifacts.apis.io/stepfun/ai-preferences/stepfun-ai-preferences.yml
stated_fields:
- train_ai
- agent_actions
summary_line: 2 quoted statements, read from StepFun's own page on 2026-11-10.
synthetic: false
tags:
- Artificial Intelligence
- LLM
- Multi-Modal
- Chat Completions
- Audio
- Speech
- Text-to-Speech
- Speech Recognition
- Image
- Real-Time
- Vector Stores
- China
---
