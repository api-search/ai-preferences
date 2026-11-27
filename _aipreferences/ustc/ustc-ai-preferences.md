---
api_specs:
- filename: ustc-health-api-openapi.yml
  format: yaml
  label: University of Science and Technology of China Health API
  slug: ustc-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ustc/openapi/ustc-health-api-openapi.yml
- filename: ustc-status-api-openapi.yml
  format: yaml
  label: University of Science and Technology of China Status API
  slug: ustc-status-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ustc/openapi/ustc-status-api-openapi.yml
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: 以任何方式（包括但不限于通过任何机器人、爬虫、其他自动设置、设置镜像）来抓取、复制本服务及其所包含的任何内容等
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
    aipref_header: null
    content_signals: null
    llms_txt_url: null
    x-probed: https://en.ustc.edu.cn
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
name: University of Science and Technology of China
provenance_date: '2026-11-10'
provider_name: University of Science and Technology of China
provider_slug: ustc
slug: ustc-ai-preferences
source_date: '2026-11-10'
source_filename: ustc-ai-preferences.yml
source_heading: AI Preferences
source_page: https://chat.ustc.edu.cn/ustchat/policies/ustchat-terms-of-use.html
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: University of Science and Technology of China\naid: ustc\nurl: https://chat.ustc.edu.cn/ustchat/policies/ustchat-terms-of-use.html\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: 以任何方式（包括但不限于通过任何机器人、爬虫、其他自动设置、设置镜像）来抓取、复制本服务及其所包含的任何内容等\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: null\n  content_signals: null\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed:\
  \ https://en.ustc.edu.cn\n"
source_yaml_url: https://artifacts.apis.io/ustc/ai-preferences/ustc-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from University of Science and Technology of China's own page on 2026-11-10.
synthetic: false
tags:
- University
- Higher Education
- Education
- China
- C9 League
- Chinese Academy of Sciences
- Research
- Identity Federation
- SSO
- Course Catalog
- Research Computing
- Open Source Mirror
---
