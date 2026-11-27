---
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: unstated
    text: null
  agent_onboarding:
    stance: prohibited
    text: 不得恶意注册丁香园账号，包括但不限于频繁注册、批量注册、使用他人身份注册或其他不以正常使用丁香园平台服务为目的的账号注册行为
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
    x-probed: https://www.dxy.cn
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
name: DXY
provenance_date: '2026-11-09'
provider_name: DXY
provider_slug: dxy
slug: dxy-ai-preferences
source_date: '2026-11-09'
source_filename: dxy-ai-preferences.yml
source_heading: AI Preferences
source_page: https://3g.dxy.cn/newh5/view/rule/userAgreement
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: DXY\naid: dxy\nurl: https://3g.dxy.cn/newh5/view/rule/userAgreement\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: prohibited\n  text: 不得恶意注册丁香园账号，包括但不限于频繁注册、批量注册、使用他人身份注册或其他不以正常使用丁香园平台服务为目的的账号注册行为\nagent_actions:\n  stance: unstated\n  text: null\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://www.dxy.cn\n"
source_yaml_url: https://artifacts.apis.io/dxy/ai-preferences/dxy-ai-preferences.yml
stated_fields:
- agent_onboarding
summary_line: 1 quoted statement, read from DXY's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Enterprise
- Healthcare
- Medical
- Pharmaceuticals
- Life Sciences
- Data
- China
- Drug Data
- Open Platform
---
