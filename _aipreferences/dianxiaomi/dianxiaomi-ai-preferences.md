---
claim_count: 3
description: ''
doc:
  agent_actions:
    stance: unstated
    text: null
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: allowed
    text: 店小秘为您提供商品标题、文案智能优化生成服务
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: null
    x-probed: https://www.dianxiaomi.com
  train_ai:
    stance: prohibited
    text: 您的输入内容仅会用于本AI服务
  train_genai:
    stance: prohibited
    text: 您的输入内容仅会用于本AI服务
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Dianxiaomi
provenance_date: '2026-11-09'
provider_name: Dianxiaomi
provider_slug: dianxiaomi
slug: dianxiaomi-ai-preferences
source_date: '2026-11-09'
source_filename: dianxiaomi-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.dianxiaomi.com/AUP.htm
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Dianxiaomi\naid: dianxiaomi\nurl: https://www.dianxiaomi.com/AUP.htm\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: 您的输入内容仅会用于本AI服务\ntrain_genai:\n  stance: prohibited\n  text: 您的输入内容仅会用于本AI服务\nai_use:\n  stance: allowed\n  text: 店小秘为您提供商品标题、文案智能优化生成服务\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: unstated\n  text: null\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://www.dianxiaomi.com\n"
source_yaml_url: https://artifacts.apis.io/dianxiaomi/ai-preferences/dianxiaomi-ai-preferences.yml
stated_fields:
- train_ai
- train_genai
- ai_use
summary_line: 3 quoted statements, read from Dianxiaomi's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Enterprise
- E-Commerce
- ERP
- Cross-Border
- Logistics
- Order Management
- Inventory
- Software-as-a-Service
---
