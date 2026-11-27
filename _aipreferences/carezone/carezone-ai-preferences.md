---
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: Attempt to access or search the Site, CareZone Services, or CareZone Content or download CareZone Content or Profile Content from the CareZone Services through the use of any engine, software, tool, agent, device, or mechanism (including spiders, robots, crawlers, data mining tools or the like)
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
    aipref_header: null
    content_signals: null
    llms_txt_url: null
    x-probed: https://carezone.com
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
name: Carezone
provenance_date: '2026-11-09'
provider_name: Carezone
provider_slug: carezone
slug: carezone-ai-preferences
source_date: '2026-11-09'
source_filename: carezone-ai-preferences.yml
source_heading: AI Preferences
source_page: https://carezone.com/tos.html
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Carezone\naid: carezone\nurl: https://carezone.com/tos.html\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: Attempt to access or search the Site, CareZone Services, or CareZone Content or download CareZone Content\n    or Profile Content from the CareZone Services through the use of any engine, software, tool, agent, device,\n    or mechanism (including spiders, robots, crawlers, data mining tools\
  \ or the like)\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: null\n  content_signals: null\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://carezone.com\n"
source_yaml_url: https://artifacts.apis.io/carezone/ai-preferences/carezone-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from Carezone's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Human Health
- Medication Management
- Digital Health
- Pharmacy
- Consumer Health
- Care Coordination
---
