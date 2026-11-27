---
api_specs:
- filename: 86hc-com-openapi.json
  format: json
  label: Hong Kong Company MCP & Corporate Registry API
  slug: hong-kong-company-mcp-corporate-registry-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/86hc-com/openapi/86hc-com-openapi.json
claim_count: 3
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: 未经书面授权，严禁任何形式的自动化爬虫或商业转售行为，违者将依法追究法律责任。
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
    ai_txt_url: https://www.86hc.com/ai.txt
    aipref_header: false
    content_signals: false
    llms_txt_url: https://www.86hc.com/llms.txt
    x-probed: https://www.86hc.com
  train_ai:
    stance: conditional
    text: 未经书面授权，擅自抓取本平台结构化知识图谱、多维清洗数据及双语对照语料库用于商业人工智能 (AI) 或大语言模型 (LLM) 训练
  train_genai:
    stance: conditional
    text: 未经书面授权，擅自抓取本平台结构化知识图谱、多维清洗数据及双语对照语料库用于商业人工智能 (AI) 或大语言模型 (LLM) 训练
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: 恒诚
provenance_date: '2026-11-09'
provider_name: 恒诚
provider_slug: 86hc-com
slug: 86hc-com-ai-preferences
source_date: '2026-11-09'
source_filename: 86hc-com-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.86hc.com/terms-of-service
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: 恒诚\naid: 86hc-com\nurl: https://www.86hc.com/terms-of-service\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: conditional\n  text: 未经书面授权，擅自抓取本平台结构化知识图谱、多维清洗数据及双语对照语料库用于商业人工智能 (AI) 或大语言模型 (LLM) 训练\ntrain_genai:\n  stance: conditional\n  text: 未经书面授权，擅自抓取本平台结构化知识图谱、多维清洗数据及双语对照语料库用于商业人工智能 (AI) 或大语言模型 (LLM) 训练\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: 未经书面授权，严禁任何形式的自动化爬虫或商业转售行为，违者将依法追究法律责任。\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url:\
  \ https://www.86hc.com/ai.txt\n  llms_txt_url: https://www.86hc.com/llms.txt\n  x-probed: https://www.86hc.com\n"
source_yaml_url: https://artifacts.apis.io/86hc-com/ai-preferences/86hc-com-ai-preferences.yml
stated_fields:
- train_ai
- train_genai
- agent_actions
summary_line: 3 quoted statements, read from 恒诚's own page on 2026-11-09.
synthetic: false
tags:
- Hong Kong
- Business Intelligence
- Due Diligence
- Corporate Services
- Compliance
---
