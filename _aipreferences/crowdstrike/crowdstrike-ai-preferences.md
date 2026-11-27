---
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: To monitor or copy materials on the Website for any unauthorized purpose or access the Website via any automatic device, process or means of access such as a robot or spider.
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
    llms_txt_url: https://www.crowdstrike.com/llms.txt
    x-probed: https://www.crowdstrike.com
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
name: CrowdStrike
provenance_date: '2026-11-09'
provider_name: CrowdStrike
provider_slug: crowdstrike
slug: crowdstrike-ai-preferences
source_date: '2026-11-09'
source_filename: crowdstrike-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.crowdstrike.com/en-us/legal/website-terms-of-use/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: CrowdStrike\naid: crowdstrike\nurl: https://www.crowdstrike.com/en-us/legal/website-terms-of-use/\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: To monitor or copy materials on the Website for any unauthorized purpose or access the Website via any automatic\n    device, process or means of access such as a robot or spider.\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header:\
  \ false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://www.crowdstrike.com/llms.txt\n  x-probed: https://www.crowdstrike.com\n"
source_yaml_url: https://artifacts.apis.io/crowdstrike/ai-preferences/crowdstrike-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from CrowdStrike's own page on 2026-11-09.
synthetic: false
tags:
- Cybersecurity
- Endpoint Security
- Endpoint Detection and Response
- Threat Intelligence
- Cloud Security
- Identity Protection
- Vulnerability Management
- SIEM
- Security Operations
- MCP
---
