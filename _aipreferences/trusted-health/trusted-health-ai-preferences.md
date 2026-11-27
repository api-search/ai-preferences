---
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: Use any robot, spider, or other automatic device, process, or means to access Trusted for any purpose, including monitoring or copying any of the material on Trusted.
  agent_onboarding:
    stance: prohibited
    text: Introduce software or automated agents to Trusted, or access Trusted so as to produce multiple accounts, generate automated messages, or to scrape, strip, or mine data from Trusted without our express written permission.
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
    llms_txt_url: https://www.trustedhealth.com/llms.txt
    x-probed: https://www.trustedhealth.com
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
name: Trusted Health
provenance_date: '2026-11-10'
provider_name: Trusted Health
provider_slug: trusted-health
slug: trusted-health-ai-preferences
source_date: '2026-11-10'
source_filename: trusted-health-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.trustedhealth.com/terms-of-service
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Trusted Health\naid: trusted-health\nurl: https://www.trustedhealth.com/terms-of-service\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: prohibited\n  text: Introduce software or automated agents to Trusted, or access Trusted so as to produce multiple accounts,\n    generate automated messages, or to scrape, strip, or mine data from Trusted without our express written permission.\nagent_actions:\n  stance: prohibited\n  text: Use any robot, spider, or other automatic\
  \ device, process, or means to access Trusted for any purpose, including\n    monitoring or copying any of the material on Trusted.\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://www.trustedhealth.com/llms.txt\n  x-probed: https://www.trustedhealth.com\n"
source_yaml_url: https://artifacts.apis.io/trusted-health/ai-preferences/trusted-health-ai-preferences.yml
stated_fields:
- agent_onboarding
- agent_actions
summary_line: 2 quoted statements, read from Trusted Health's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Marketplace
- Healthcare
- Nursing
- Staffing
- Travel Nursing
- Allied Health
- Workforce
---
