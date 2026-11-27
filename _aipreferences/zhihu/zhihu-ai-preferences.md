---
claim_count: 4
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: 包括但不限于使用任何自动化程序、软件或类似工具接入知乎，收集或处理其中信息、内容。
  agent_onboarding:
    stance: prohibited
    text: 不得恶意注册知乎账号（包括但不限于频繁注册、批量注册账号等行为）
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
    x-probed: https://zhihu.com
  train_ai:
    stance: prohibited
    text: 不得抓取知乎上的内容或将抓取后的内容用于自己的网站、用于技术（包括但不限于大语言模型、其他人工智能、算法模型等）研发或数据训练或者用于其他商业目的。
  train_genai:
    stance: prohibited
    text: 不得抓取知乎上的内容或将抓取后的内容用于自己的网站、用于技术（包括但不限于大语言模型、其他人工智能、算法模型等）研发或数据训练或者用于其他商业目的。
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Zhihu
provenance_date: '2026-11-10'
provider_name: Zhihu
provider_slug: zhihu
slug: zhihu-ai-preferences
source_date: '2026-11-10'
source_filename: zhihu-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.zhihu.com/term/zhihu-terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Zhihu\naid: zhihu\nurl: https://www.zhihu.com/term/zhihu-terms\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: 不得抓取知乎上的内容或将抓取后的内容用于自己的网站、用于技术（包括但不限于大语言模型、其他人工智能、算法模型等）研发或数据训练或者用于其他商业目的。\ntrain_genai:\n  stance: prohibited\n  text: 不得抓取知乎上的内容或将抓取后的内容用于自己的网站、用于技术（包括但不限于大语言模型、其他人工智能、算法模型等）研发或数据训练或者用于其他商业目的。\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: prohibited\n  text: 不得恶意注册知乎账号（包括但不限于频繁注册、批量注册账号等行为）\nagent_actions:\n  stance: prohibited\n  text: 包括但不限于使用任何自动化程序、软件或类似工具接入知乎，收集或处理其中信息、内容。\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header:\
  \ null\n  content_signals: null\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://zhihu.com\n"
source_yaml_url: https://artifacts.apis.io/zhihu/ai-preferences/zhihu-ai-preferences.yml
stated_fields:
- train_ai
- train_genai
- agent_onboarding
- agent_actions
summary_line: 4 quoted statements, read from Zhihu's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Media Entertainment
- Q&A
- Knowledge Sharing
- Community
- Content Platform
- Social
- China
---
