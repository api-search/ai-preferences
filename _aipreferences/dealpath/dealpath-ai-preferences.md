---
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: access or search the Services (or download any data or content contained therein or transmitted thereby) through the use of any engine, software, tool, agent, device or mechanism (including spiders, robots, crawlers or any other similar data mining tools) other than software or Services features provided by Dealpath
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
    llms_txt_url: http://www.dealpath.com/llms.txt
    x-probed: https://dealpath.com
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
name: Dealpath
provenance_date: '2026-11-09'
provider_name: Dealpath
provider_slug: dealpath
slug: dealpath-ai-preferences
source_date: '2026-11-09'
source_filename: dealpath-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.dealpath.com/tos/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Dealpath\naid: dealpath\nurl: https://www.dealpath.com/tos/\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\n  truncated: true\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: access or search the Services (or download any data or content contained therein or transmitted thereby)\n    through the use of any engine, software, tool, agent, device or mechanism (including spiders, robots, crawlers\n    or any other similar data mining tools) other\
  \ than software or Services features provided by Dealpath\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: http://www.dealpath.com/llms.txt\n  x-probed: https://dealpath.com\n"
source_yaml_url: https://artifacts.apis.io/dealpath/ai-preferences/dealpath-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from Dealpath's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Real Estate
- PropTech
- Deal Management
- Commercial Real Estate
- Investment Management
- Real Estate Technology
---
