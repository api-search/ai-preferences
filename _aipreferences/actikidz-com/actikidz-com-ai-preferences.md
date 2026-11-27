---
claim_count: 3
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: 未经书面许可，使用爬虫、机器人或脚本批量抓取平台数据
  agent_onboarding:
    stance: prohibited
    text: 批量注册账户或滥用邀请码
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: allowed
    text: 本平台部分功能使用 AI 生成内容，例如课堂报告评语草稿、试卷批改建议、课程翻译和营销文案。
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: true
    llms_txt_url: https://actikidz.com/llms.txt
    x-probed: https://actikidz.com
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
name: ActiKidz
provenance_date: '2026-11-09'
provider_name: ActiKidz
provider_slug: actikidz-com
slug: actikidz-com-ai-preferences
source_date: '2026-11-09'
source_filename: actikidz-com-ai-preferences.yml
source_heading: AI Preferences
source_page: https://actikidz.com/terms-of-service
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: ActiKidz\naid: actikidz-com\nurl: https://actikidz.com/terms-of-service\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: allowed\n  text: 本平台部分功能使用 AI 生成内容，例如课堂报告评语草稿、试卷批改建议、课程翻译和营销文案。\nagent_onboarding:\n  stance: prohibited\n  text: 批量注册账户或滥用邀请码\nagent_actions:\n  stance: prohibited\n  text: 未经书面许可，使用爬虫、机器人或脚本批量抓取平台数据\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: true\n  ai_txt_url: null\n  llms_txt_url: https://actikidz.com/llms.txt\n  x-probed: https://actikidz.com\n"
source_yaml_url: https://artifacts.apis.io/actikidz-com/ai-preferences/actikidz-com-ai-preferences.yml
stated_fields:
- ai_use
- agent_onboarding
- agent_actions
summary_line: 3 quoted statements, read from ActiKidz's own page on 2026-11-09.
synthetic: false
tags:
- Education
- Platform
- Children
- Courses
- Activities
---
