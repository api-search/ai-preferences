---
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: Attempt to access or search the Services or Content or download Content from the Services through the use of any engine, software, tool, agent, device or mechanism (including spiders, robots, crawlers, data mining tools or the like) other than the software and/or search agents provided by Elysium Health or other generally available third party web browsers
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
    llms_txt_url: https://www.elysiumhealth.com/llms.txt
    x-probed: https://www.elysiumhealth.com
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
name: Elysium Health
provenance_date: '2026-11-09'
provider_name: Elysium Health
provider_slug: elysium
slug: elysium-ai-preferences
source_date: '2026-11-09'
source_filename: elysium-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.elysiumhealth.com/policies/terms-of-service
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Elysium Health\naid: elysium\nurl: https://www.elysiumhealth.com/policies/terms-of-service\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: Attempt to access or search the Services or Content or download Content from the Services through the use\n    of any engine, software, tool, agent, device or mechanism (including spiders, robots, crawlers, data mining\n    tools or the like) other than the software\
  \ and/or search agents provided by Elysium Health or other generally\n    available third party web browsers\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://www.elysiumhealth.com/llms.txt\n  x-probed: https://www.elysiumhealth.com\n"
source_yaml_url: https://artifacts.apis.io/elysium/ai-preferences/elysium-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from Elysium Health's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Health
- Longevity
- Supplements
- Consumer Health
- Diagnostics
- Agentic Commerce
- Universal Commerce Protocol
- Shopify
- E-Commerce
- MCP
---
