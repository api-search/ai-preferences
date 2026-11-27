---
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: access, monitor, copy, or extract the Services using a robot, spider, script or other automated means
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
    x-probed: https://www.hulu.com
  train_ai:
    stance: prohibited
    text: in connection with any use, creation, development, modification, prompting, fine-tuning, training, testing, benchmarking or validation of any artificial intelligence or machine learning tool, model, system, algorithm, product or other technology
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Hulu
provenance_date: '2026-11-09'
provider_name: Hulu
provider_slug: hulu
slug: hulu-ai-preferences
source_date: '2026-11-09'
source_filename: hulu-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.hulu.com/subscriber_agreement
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Hulu\naid: hulu\nurl: https://www.hulu.com/subscriber_agreement\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: in connection with any use, creation, development, modification, prompting, fine-tuning, training, testing,\n    benchmarking or validation of any artificial intelligence or machine learning tool, model, system, algorithm,\n    product or other technology\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: access, monitor, copy, or extract\
  \ the Services using a robot, spider, script or other automated means\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://www.hulu.com\n"
source_yaml_url: https://artifacts.apis.io/hulu/ai-preferences/hulu-ai-preferences.yml
stated_fields:
- train_ai
- agent_actions
summary_line: 2 quoted statements, read from Hulu's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Streaming
- Video
- Entertainment
- Subscription
---
