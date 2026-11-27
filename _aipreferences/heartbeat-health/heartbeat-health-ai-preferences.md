---
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: launch an automated program or script, including, but not limited to, web spiders, web crawlers, web robots, web ants, web indexers, bots, viruses or worms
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
    x-probed: https://heartbeathealth.com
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
name: Heartbeat Health
provenance_date: '2026-11-09'
provider_name: Heartbeat Health
provider_slug: heartbeat-health
slug: heartbeat-health-ai-preferences
source_date: '2026-11-09'
source_filename: heartbeat-health-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.heartbeathealth.com/general-terms/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Heartbeat Health\naid: heartbeat-health\nurl: https://www.heartbeathealth.com/general-terms/\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\n  truncated: true\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: launch an automated program or script, including, but not limited to, web spiders, web crawlers, web robots,\n    web ants, web indexers, bots, viruses or worms\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header:\
  \ false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://heartbeathealth.com\n"
source_yaml_url: https://artifacts.apis.io/heartbeat-health/ai-preferences/heartbeat-health-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from Heartbeat Health's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Health Wellness
- Cardiology
- Telehealth
- Remote Patient Monitoring
- Digital Health
- Cardiovascular Care
---
