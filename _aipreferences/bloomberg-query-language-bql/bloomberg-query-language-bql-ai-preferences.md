---
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: conditional
    text: You shall not use or attempt to use any “scraper,” “robot,” “bot,” “spider,” “data mining,” “computer code,” or any other automate device, program, tool, algorithm, process or methodology to access, acquire, copy, or monitor any portion of the Service, any data or content found on or accessed through the Service, or any other Service information without the prior express written consent of BLP.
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
    x-probed: https://bloomberg.com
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
name: Bloomberg Query Language (BQL)
provenance_date: '2026-11-09'
provider_name: Bloomberg Query Language (BQL)
provider_slug: bloomberg-query-language-bql
slug: bloomberg-query-language-bql-ai-preferences
source_date: '2026-11-09'
source_filename: bloomberg-query-language-bql-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.bloomberg.com/notices/tos/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Bloomberg Query Language (BQL)\naid: bloomberg-query-language-bql\nurl: https://www.bloomberg.com/notices/tos/\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\n  truncated: true\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: conditional\n  text: You shall not use or attempt to use any “scraper,” “robot,” “bot,” “spider,” “data mining,” “computer code,”\n    or any other automate device, program, tool, algorithm, process or methodology to access, acquire, copy,\
  \ or\n    monitor any portion of the Service, any data or content found on or accessed through the Service, or any other\n    Service information without the prior express written consent of BLP.\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://bloomberg.com\n"
source_yaml_url: https://artifacts.apis.io/bloomberg-query-language-bql/ai-preferences/bloomberg-query-language-bql-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from Bloomberg Query Language (BQL)'s own page on 2026-11-09.
synthetic: false
tags:
- BQL
- Query Language
- Financial Data
- Analytics
- Data Query
- Bloomberg
---
