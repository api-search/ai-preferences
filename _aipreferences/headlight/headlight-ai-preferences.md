---
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: engage in or use any data mining, robots, spider, scraping, or similar data gathering, extraction methods, or automated means to access the Service for any purpose without our express prior written permission
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: conditional
    text: We may use automated systems and AI-enabled tools to operate, provide, enhance, secure, and improve the Service (for example, to provide customer support, route and triage requests, detect fraud or security issues, reduce spam and abuse, and develop, test, and improve features).
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: null
    x-probed: https://headlight.health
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
name: Headlight
provenance_date: '2026-11-09'
provider_name: Headlight
provider_slug: headlight
slug: headlight-ai-preferences
source_date: '2026-11-09'
source_filename: headlight-ai-preferences.yml
source_heading: AI Preferences
source_page: https://headlight.health/terms-of-service/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Headlight\naid: headlight\nurl: https://headlight.health/terms-of-service/\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\n  truncated: true\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: conditional\n  text: We may use automated systems and AI-enabled tools to operate, provide, enhance, secure, and improve the\n    Service (for example, to provide customer support, route and triage requests, detect fraud or security issues,\n    reduce spam and abuse, and develop, test, and improve features).\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n\
  \  stance: prohibited\n  text: engage in or use any data mining, robots, spider, scraping, or similar data gathering, extraction methods,\n    or automated means to access the Service for any purpose without our express prior written permission\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://headlight.health\n"
source_yaml_url: https://artifacts.apis.io/headlight/ai-preferences/headlight-ai-preferences.yml
stated_fields:
- ai_use
- agent_actions
summary_line: 2 quoted statements, read from Headlight's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Health Tech
- Mental Health
- Telehealth
- Teletherapy
- Psychiatry
- Behavioral Health
- Healthcare
---
