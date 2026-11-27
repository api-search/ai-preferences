---
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: Use or attempt to use any manual process, engine, software, tool, agent, or other device or mechanism (including, without limitation, browsers, spiders, robots, avatars, or intelligent agents) to harvest, monitor, or otherwise collect information from the Services for any use, including, without limitation, use on third-party websites, without our consent
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: conditional
    text: Rovi Health may use artificial intelligence and other automated tools to support certain aspects of the Services, including routing user inquiries, drafting communications for clinician review
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: null
    x-probed: https://www.rovi.health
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
name: Rovi Health
provenance_date: '2026-11-10'
provider_name: Rovi Health
provider_slug: rovi-health
slug: rovi-health-ai-preferences
source_date: '2026-11-10'
source_filename: rovi-health-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.rovi.health/terms-of-service
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Rovi Health\naid: rovi-health\nurl: https://www.rovi.health/terms-of-service\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: conditional\n  text: Rovi Health may use artificial intelligence and other automated tools to support certain aspects of the\n    Services, including routing user inquiries, drafting communications for clinician review\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: Use or attempt to use any manual process, engine, software, tool, agent, or other\
  \ device or mechanism (including,\n    without limitation, browsers, spiders, robots, avatars, or intelligent agents) to harvest, monitor, or otherwise\n    collect information from the Services for any use, including, without limitation, use on third-party websites,\n    without our consent\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://www.rovi.health\n"
source_yaml_url: https://artifacts.apis.io/rovi-health/ai-preferences/rovi-health-ai-preferences.yml
stated_fields:
- ai_use
- agent_actions
summary_line: 2 quoted statements, read from Rovi Health's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Health
- Healthcare
- Digital Health
- Health Insurance
- Care Navigation
- Employer Benefits
- Telehealth
---
