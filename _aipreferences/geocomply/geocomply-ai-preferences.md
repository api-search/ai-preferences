---
claim_count: 3
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: not monitor, gather, copy, or distribute the Content (except as may be a result of standard search engine activity or use of a standard browser) on the Services by using any robot, rover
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
    x-probed: https://geocomply.com
  train_ai:
    stance: prohibited
    text: not access the Services using automated means for the purposes of data mining or other data extraction methods for compiling, training, or otherwise contributing to the development of any large language models or other computational modeling datasets
  train_genai:
    stance: prohibited
    text: not access the Services using automated means for the purposes of data mining or other data extraction methods for compiling, training, or otherwise contributing to the development of any large language models
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Geocomply
provenance_date: '2026-11-09'
provider_name: Geocomply
provider_slug: geocomply
slug: geocomply-ai-preferences
source_date: '2026-11-09'
source_filename: geocomply-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.geocomply.com/application-terms-of-use/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Geocomply\naid: geocomply\nurl: https://www.geocomply.com/application-terms-of-use/\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\n  truncated: true\ntrain_ai:\n  stance: prohibited\n  text: not access the Services using automated means for the purposes of data mining or other data extraction methods\n    for compiling, training, or otherwise contributing to the development of any large language models or other\n    computational modeling datasets\ntrain_genai:\n  stance: prohibited\n  text: not access the Services using automated means for the purposes of data mining or other data extraction methods\n    for compiling, training,\
  \ or otherwise contributing to the development of any large language models\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: not monitor, gather, copy, or distribute the Content (except as may be a result of standard search engine\n    activity or use of a standard browser) on the Services by using any robot, rover\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://geocomply.com\n"
source_yaml_url: https://artifacts.apis.io/geocomply/ai-preferences/geocomply-ai-preferences.yml
stated_fields:
- train_ai
- train_genai
- agent_actions
summary_line: 3 quoted statements, read from Geocomply's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Geolocation
- Compliance
- Fraud Prevention
- Identity Verification
- KYC
- iGaming
- Financial Services
- Security
---
