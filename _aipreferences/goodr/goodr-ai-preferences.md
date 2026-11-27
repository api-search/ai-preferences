---
claim_count: 3
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: except as may be the result of standard search engine or Internet browser usage, use, launch, develop, or distribute any automated system, including without limitation, any spider, robot, cheat utility, scraper, or offline reader that accesses the Site
  agent_onboarding:
    stance: prohibited
    text: creating user accounts by automated means or under false pretenses.
  agent_purchases:
    stance: prohibited
    text: use a buying agent or purchasing agent to make purchases on the Site.
  ai_use:
    stance: unstated
    text: null
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: null
    x-probed: https://goodr.co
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
name: Goodr
provenance_date: '2026-11-09'
provider_name: Goodr
provider_slug: goodr
slug: goodr-ai-preferences
source_date: '2026-11-09'
source_filename: goodr-ai-preferences.yml
source_heading: AI Preferences
source_page: https://goodr.co/terms/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Goodr\naid: goodr\nurl: https://goodr.co/terms/\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: prohibited\n  text: creating user accounts by automated means or under false pretenses.\nagent_actions:\n  stance: prohibited\n  text: except as may be the result of standard search engine or Internet browser usage, use, launch, develop, or\n    distribute any automated system, including without limitation, any spider, robot, cheat utility, scraper, or\n    offline reader\
  \ that accesses the Site\nagent_purchases:\n  stance: prohibited\n  text: use a buying agent or purchasing agent to make purchases on the Site.\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://goodr.co\n"
source_yaml_url: https://artifacts.apis.io/goodr/ai-preferences/goodr-ai-preferences.yml
stated_fields:
- agent_onboarding
- agent_actions
- agent_purchases
summary_line: 3 quoted statements, read from Goodr's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Food Waste
- Sustainability
- Food Recovery
- Hunger Relief
- Logistics
- Impact
- Waste Management
---
