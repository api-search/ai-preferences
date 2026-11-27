---
claim_count: 3
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: use any robot, spider, scraper, or other automated means to access, monitor, or copy any part of the Platform
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: allowed
    text: Company may use third-party AI service providers, including OpenAI
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: null
    x-probed: https://withdouble.com
  train_ai:
    stance: conditional
    text: use the AI Content to market, enhance, and improve the Services (including the AI Features) and to develop new service offerings
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Double
provenance_date: '2026-11-09'
provider_name: Double
provider_slug: double
slug: double-ai-preferences
source_date: '2026-11-09'
source_filename: double-ai-preferences.yml
source_heading: AI Preferences
source_page: https://withdouble.com/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Double\naid: double\nurl: https://withdouble.com/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\n  truncated: true\ntrain_ai:\n  stance: conditional\n  text: use the AI Content to market, enhance, and improve the Services (including the AI Features) and to develop\n    new service offerings\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: allowed\n  text: Company may use third-party AI service providers, including OpenAI\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: use any robot, spider, scraper, or other automated means to access, monitor, or copy\
  \ any part of the Platform\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://withdouble.com\n"
source_yaml_url: https://artifacts.apis.io/double/ai-preferences/double-ai-preferences.yml
stated_fields:
- train_ai
- ai_use
- agent_actions
summary_line: 3 quoted statements, read from Double's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Future Of Work
- Executive Assistant
- Virtual Assistant
- Productivity
- Delegation
- AI Assistant
- Remote Work
---
