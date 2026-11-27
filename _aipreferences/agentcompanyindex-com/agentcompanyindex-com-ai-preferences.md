---
claim_count: 3
description: ''
doc:
  agent_actions:
    stance: conditional
    text: Automated clients identify themselves honestly (user agent, MCP client name) and respect robots.txt and rate limits; calls beyond the limits are refused
  agent_onboarding:
    stance: conditional
    text: The listing tools act for a company. Use them only for a company you are authorised to represent; approving a draft accepts the Listing Terms on its behalf.
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: allowed
    text: You may use records to answer your users’ questions.
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: true
    llms_txt_url: https://agentcompanyindex.com/llms.txt
    x-probed: https://agentcompanyindex.com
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
name: Agent Company Index
provenance_date: '2026-11-09'
provider_name: Agent Company Index
provider_slug: agentcompanyindex-com
slug: agentcompanyindex-com-ai-preferences
source_date: '2026-11-09'
source_filename: agentcompanyindex-com-ai-preferences.yml
source_heading: AI Preferences
source_page: https://agentcompanyindex.com/legal/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Agent Company Index\naid: agentcompanyindex-com\nurl: https://agentcompanyindex.com/legal/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: allowed\n  text: You may use records to answer your users’ questions.\nagent_onboarding:\n  stance: conditional\n  text: The listing tools act for a company. Use them only for a company you are authorised to represent; approving\n    a draft accepts the Listing Terms on its behalf.\nagent_actions:\n  stance: conditional\n  text: Automated clients identify themselves honestly\
  \ (user agent, MCP client name) and respect robots.txt and\n    rate limits; calls beyond the limits are refused\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: true\n  ai_txt_url: null\n  llms_txt_url: https://agentcompanyindex.com/llms.txt\n  x-probed: https://agentcompanyindex.com\n"
source_yaml_url: https://artifacts.apis.io/agentcompanyindex-com/ai-preferences/agentcompanyindex-com-ai-preferences.yml
stated_fields:
- ai_use
- agent_onboarding
- agent_actions
summary_line: 3 quoted statements, read from Agent Company Index's own page on 2026-11-09.
synthetic: false
tags:
- Directory
- Artificial Intelligence
- Companies
- Services
- Marketplace
---
