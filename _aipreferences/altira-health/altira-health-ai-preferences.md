---
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: use any robot, spider, data scraping, or extraction tool or similar mechanism with respect to the Platform or the Services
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
    llms_txt_url: https://www.altirahealth.com/llms.txt
    x-probed: https://www.altirahealth.com
  train_ai:
    stance: allowed
    text: (ii) for machine learning model training, algorithm improvement, benchmarking, and product development purposes
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Altira Health
provenance_date: '2026-11-09'
provider_name: Altira Health
provider_slug: altira-health
slug: altira-health-ai-preferences
source_date: '2026-11-09'
source_filename: altira-health-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.altirahealth.com/terms-conditions
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Altira Health\naid: altira-health\nurl: https://www.altirahealth.com/terms-conditions\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: allowed\n  text: (ii) for machine learning model training, algorithm improvement, benchmarking, and product development purposes\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: use any robot, spider, data scraping, or extraction tool or similar mechanism with respect to the Platform\n    or the Services\nagent_purchases:\n  stance: unstated\n\
  \  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://www.altirahealth.com/llms.txt\n  x-probed: https://www.altirahealth.com\n"
source_yaml_url: https://artifacts.apis.io/altira-health/ai-preferences/altira-health-ai-preferences.yml
stated_fields:
- train_ai
- agent_actions
summary_line: 2 quoted statements, read from Altira Health's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Healthcare
- Health Tech
- Clinical
- Artificial Intelligence
- Patient Engagement
- Electronic Health Records
- Voice
- SMS
---
