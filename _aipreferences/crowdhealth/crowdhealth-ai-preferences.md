---
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: Unless CrowdHealth has authorized it in writing, you may not access or use the Service, including any CrowdHealth API, server, or other system, through any other means, including bots, scrapers, crawlers, scripts, AI agents, or third-party clients.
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
    x-probed: https://www.joincrowdhealth.com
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
name: CrowdHealth
provenance_date: '2026-11-09'
provider_name: CrowdHealth
provider_slug: crowdhealth
slug: crowdhealth-ai-preferences
source_date: '2026-11-09'
source_filename: crowdhealth-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.joincrowdhealth.com/terms-and-conditions
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: CrowdHealth\naid: crowdhealth\nurl: https://www.joincrowdhealth.com/terms-and-conditions\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: Unless CrowdHealth has authorized it in writing, you may not access or use the Service, including any CrowdHealth\n    API, server, or other system, through any other means, including bots, scrapers, crawlers, scripts, AI agents,\n    or third-party clients.\n\
  agent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://www.joincrowdhealth.com\n"
source_yaml_url: https://artifacts.apis.io/crowdhealth/ai-preferences/crowdhealth-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from CrowdHealth's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Health
- Healthcare
- Health Insurance
- Health Sharing
- Crowdfunding
- Medical Billing
- Consumer Health
- Insurance Alternative
- Fintech
---
