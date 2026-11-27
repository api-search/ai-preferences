---
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: 未经公司许可，任何人不得擅自使用（包括但不限于通过任何机器人、蜘蛛等程序或设备监视、复制、传播、展示、镜像、上载、下载）“辅布司”及相关服务中的内容。
  agent_onboarding:
    stance: prohibited
    text: 恶意注册“辅布司”及相关服务的账号，包括但不限于频繁、批量注册账号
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
    x-probed: https://www.360leiliang.com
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
name: 360leiliang
provenance_date: '2026-11-09'
provider_name: 360leiliang
provider_slug: 360leiliang
slug: 360leiliang-ai-preferences
source_date: '2026-11-09'
source_filename: 360leiliang-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.360leiliang.com/userAgreement.html
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: 360leiliang\naid: 360leiliang\nurl: https://www.360leiliang.com/userAgreement.html\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: prohibited\n  text: 恶意注册“辅布司”及相关服务的账号，包括但不限于频繁、批量注册账号\nagent_actions:\n  stance: prohibited\n  text: 未经公司许可，任何人不得擅自使用（包括但不限于通过任何机器人、蜘蛛等程序或设备监视、复制、传播、展示、镜像、上载、下载）“辅布司”及相关服务中的内容。\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: null\n  content_signals: null\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed:\
  \ https://www.360leiliang.com\n"
source_yaml_url: https://artifacts.apis.io/360leiliang/ai-preferences/360leiliang-ai-preferences.yml
stated_fields:
- agent_onboarding
- agent_actions
summary_line: 2 quoted statements, read from 360leiliang's own page on 2026-11-09.
synthetic: false
tags:
- Textiles
- Lace
- Fabric
- Apparel
- Manufacturing
- B2B Marketplace
- E-Commerce
- Supply Chain
- China
- Company
---
