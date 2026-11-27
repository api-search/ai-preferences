---
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: use or launch any automated system (such as “robots” or “scrapers”) to access the Service for data extraction or similar purposes, except as may be expressly permitted by us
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
    llms_txt_url: https://chargeautomation.com/llms.txt
    x-probed: https://chargeautomation.com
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
name: ChargeAutomation
provenance_date: '2026-11-09'
provider_name: ChargeAutomation
provider_slug: chargeautomation
slug: chargeautomation-ai-preferences
source_date: '2026-11-09'
source_filename: chargeautomation-ai-preferences.yml
source_heading: AI Preferences
source_page: https://chargeautomation.com/terms-of-service/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: ChargeAutomation\naid: chargeautomation\nurl: https://chargeautomation.com/terms-of-service/\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: use or launch any automated system (such as “robots” or “scrapers”) to access the Service for data extraction\n    or similar purposes, except as may be expressly permitted by us\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header:\
  \ false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://chargeautomation.com/llms.txt\n  x-probed: https://chargeautomation.com\n"
source_yaml_url: https://artifacts.apis.io/chargeautomation/ai-preferences/chargeautomation-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from ChargeAutomation's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Hospitality
- Guest Experience
- Payments
- Property Management
---
