---
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: including but not limited to Denial of Service (DoS), monitoring, crawling, spamming, using bots or scripts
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
    x-probed: https://www.cisco.com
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
name: Cisco ACI
provenance_date: '2026-11-09'
provider_name: Cisco ACI
provider_slug: cisco-aci
slug: cisco-aci-ai-preferences
source_date: '2026-11-09'
source_filename: cisco-aci-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.cisco.com/c/en/us/about/legal/terms-conditions.html
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Cisco ACI\naid: cisco-aci\nurl: https://www.cisco.com/c/en/us/about/legal/terms-conditions.html\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: including but not limited to Denial of Service (DoS), monitoring, crawling, spamming, using bots or scripts\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: null\n  content_signals: null\n  ai_txt_url: null\n  llms_txt_url:\
  \ null\n  x-probed: https://www.cisco.com\n"
source_yaml_url: https://artifacts.apis.io/cisco-aci/ai-preferences/cisco-aci-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from Cisco ACI's own page on 2026-11-09.
synthetic: false
tags:
- SDN
- Data Center
- Networking
- Fabric
- Automation
- Enterprise
- Network Automation
- Infrastructure
- Controller
- REST API
---
