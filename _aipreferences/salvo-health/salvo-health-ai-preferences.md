---
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: Use or attempt to use any manual process, engine, software, tool, agent, or other device or mechanism (including, without limitation, browsers, spiders, robots, avatars, or intelligent agents) to harvest, monitor, or otherwise collect information from the Services for any use, including, without limitation, use on third-party websites, without Our consent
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
    x-probed: https://www.salvohealth.com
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
name: Salvo Health
provenance_date: '2026-11-10'
provider_name: Salvo Health
provider_slug: salvo-health
slug: salvo-health-ai-preferences
source_date: '2026-11-10'
source_filename: salvo-health-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.salvohealth.com/terms-of-service
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Salvo Health\naid: salvo-health\nurl: https://www.salvohealth.com/terms-of-service\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: Use or attempt to use any manual process, engine, software, tool, agent, or other device or mechanism (including,\n    without limitation, browsers, spiders, robots, avatars, or intelligent agents) to harvest, monitor, or otherwise\n    collect information from the Services\
  \ for any use, including, without limitation, use on third-party websites,\n    without Our consent\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://www.salvohealth.com\n"
source_yaml_url: https://artifacts.apis.io/salvo-health/ai-preferences/salvo-health-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from Salvo Health's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Healthcare
- Digital Health
- Gastrointestinal
- Metabolic Health
- Remote Patient Monitoring
- Virtual Care
- EHR Integration
---
