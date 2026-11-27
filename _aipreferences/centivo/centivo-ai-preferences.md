---
claim_count: 3
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: use, launch, develop, or distribute any automated system, including without limitation, any spider, robot, cheat utility, scraper, or offline reader that accesses the Services
  agent_onboarding:
    stance: prohibited
    text: creating user accounts by automated means or under false pretenses
  agent_purchases:
    stance: prohibited
    text: to use a buying agent or purchasing agent to make purchases through the Services
  ai_use:
    stance: unstated
    text: null
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: null
    x-probed: https://centivo.com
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
name: Centivo
provenance_date: '2026-11-09'
provider_name: Centivo
provider_slug: centivo
slug: centivo-ai-preferences
source_date: '2026-11-09'
source_filename: centivo-ai-preferences.yml
source_heading: AI Preferences
source_page: https://centivo.com/terms-of-service/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Centivo\naid: centivo\nurl: https://centivo.com/terms-of-service/\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: prohibited\n  text: creating user accounts by automated means or under false pretenses\nagent_actions:\n  stance: prohibited\n  text: use, launch, develop, or distribute any automated system, including without limitation, any spider, robot,\n    cheat utility, scraper, or offline reader that accesses the Services\nagent_purchases:\n  stance: prohibited\n\
  \  text: to use a buying agent or purchasing agent to make purchases through the Services\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://centivo.com\n"
source_yaml_url: https://artifacts.apis.io/centivo/ai-preferences/centivo-ai-preferences.yml
stated_fields:
- agent_onboarding
- agent_actions
- agent_purchases
summary_line: 3 quoted statements, read from Centivo's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Healthcare
- Health Insurance
- Health Plans
- Employee Benefits
- Self-Funded
- Primary Care
---
