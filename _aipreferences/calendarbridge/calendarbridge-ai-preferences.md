---
claim_count: 3
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: “Crawls,” “scrapes,” or “spiders” any page, data, or portion of or relating to the Services or Content (through use of manual or automated means)
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: conditional
    text: if you create a configuration for our AI assistant or email our AI assistant (currently at assistant@ai.calendarbridge.com), you authorize CalendarBridge to process your requests using third-party AI services.
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: null
    x-probed: https://calendarbridge.com
  train_ai:
    stance: prohibited
    text: CalendarBridge does not use your Personal Information to train or improve its own machine learning models.
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: CalendarBridge
provenance_date: '2026-11-09'
provider_name: CalendarBridge
provider_slug: calendarbridge
slug: calendarbridge-ai-preferences
source_date: '2026-11-09'
source_filename: calendarbridge-ai-preferences.yml
source_heading: AI Preferences
source_page: https://calendarbridge.com/terms-and-privacy/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: CalendarBridge\naid: calendarbridge\nurl: https://calendarbridge.com/terms-and-privacy/\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: CalendarBridge does not use your Personal Information to train or improve its own machine learning models.\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: conditional\n  text: if you create a configuration for our AI assistant or email our AI assistant (currently at assistant@ai.calendarbridge.com),\n    you authorize CalendarBridge to process your requests using third-party AI services.\nagent_onboarding:\n  stance: unstated\n  text:\
  \ null\nagent_actions:\n  stance: prohibited\n  text: “Crawls,” “scrapes,” or “spiders” any page, data, or portion of or relating to the Services or Content (through\n    use of manual or automated means)\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://calendarbridge.com\n"
source_yaml_url: https://artifacts.apis.io/calendarbridge/ai-preferences/calendarbridge-ai-preferences.yml
stated_fields:
- train_ai
- ai_use
- agent_actions
summary_line: 3 quoted statements, read from CalendarBridge's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Calendar
- Scheduling
- Integration
---
