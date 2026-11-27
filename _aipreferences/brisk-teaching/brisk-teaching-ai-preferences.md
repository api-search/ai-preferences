---
claim_count: 3
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: use any automated system, including but not limited to “robots,” “spiders,” “offline readers,” etc., to access the Services in a manner that sends more request messages to the Brisk servers than a human can reasonably produce in the same period of time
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
    llms_txt_url: https://www.briskteaching.com/llms.txt
    x-probed: https://www.briskteaching.com
  train_ai:
    stance: prohibited
    text: You shall not represent that Output was human-generated or use any Output to train your own machine learning models.
  train_genai:
    stance: prohibited
    text: use any Output to train your own machine learning models.
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Brisk Teaching
provenance_date: '2026-11-09'
provider_name: Brisk Teaching
provider_slug: brisk-teaching
slug: brisk-teaching-ai-preferences
source_date: '2026-11-09'
source_filename: brisk-teaching-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.briskteaching.com/privacy/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Brisk Teaching\naid: brisk-teaching\nurl: https://www.briskteaching.com/privacy/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: You shall not represent that Output was human-generated or use any Output to train your own machine learning\n    models.\ntrain_genai:\n  stance: prohibited\n  text: use any Output to train your own machine learning models.\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: use any automated system, including but not limited to “robots,” “spiders,” “offline readers,”\
  \ etc., to\n    access the Services in a manner that sends more request messages to the Brisk servers than a human can reasonably\n    produce in the same period of time\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://www.briskteaching.com/llms.txt\n  x-probed: https://www.briskteaching.com\n"
source_yaml_url: https://artifacts.apis.io/brisk-teaching/ai-preferences/brisk-teaching-ai-preferences.yml
stated_fields:
- train_ai
- train_genai
- agent_actions
summary_line: 3 quoted statements, read from Brisk Teaching's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Artificial Intelligence
- Education
- EdTech
- K-12
- Teaching
- Software-as-a-Service
---
