---
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: (12) use or attempt to use any software, search engine, or other device to navigate or search the Site or use any data mining, robots, or similar data gathering and extraction methods in connection with the Site.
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
    x-probed: https://www.advantive.com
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
name: Advantive
provenance_date: '2026-11-09'
provider_name: Advantive
provider_slug: advantive
slug: advantive-ai-preferences
source_date: '2026-11-09'
source_filename: advantive-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.advantive.com/legal/terms-of-use/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Advantive\naid: advantive\nurl: https://www.advantive.com/legal/terms-of-use/\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: (12) use or attempt to use any software, search engine, or other device to navigate or search the Site or\n    use any data mining, robots, or similar data gathering and extraction methods in connection with the Site.\nagent_purchases:\n  stance: unstated\n  text: null\n\
  signals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://www.advantive.com\n"
source_yaml_url: https://artifacts.apis.io/advantive/ai-preferences/advantive-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from Advantive's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Manufacturing
- Distribution
- ERP
- MES
- Quality Management
- Statistical Process Control
- Supply Chain
- Operations Software
---
