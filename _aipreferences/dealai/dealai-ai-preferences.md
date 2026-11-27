---
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: access, search, or otherwise use any portion of the Service through the use of any engine, software, tool, agent, device, or mechanism (including spiders, robots, crawlers, and data mining tools) other than the software or search agents provided by deal.ai
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: allowed
    text: the Service, by its nature, may send Input (as defined below) to third-party services, including OpenAI and other AI service providers
  signals:
    ai_txt_url: null
    aipref_header: null
    content_signals: null
    llms_txt_url: null
    x-probed: https://home.deal.ai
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
name: Deal.ai
provenance_date: '2026-11-09'
provider_name: Deal.ai
provider_slug: dealai
slug: dealai-ai-preferences
source_date: '2026-11-09'
source_filename: dealai-ai-preferences.yml
source_heading: AI Preferences
source_page: https://home.deal.ai/tos
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Deal.ai\naid: dealai\nurl: https://home.deal.ai/tos\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\n  truncated: true\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: allowed\n  text: the Service, by its nature, may send Input (as defined below) to third-party services, including OpenAI\n    and other AI service providers\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: access, search, or otherwise use any portion of the Service through the use of any engine, software, tool,\n    agent, device, or mechanism (including\
  \ spiders, robots, crawlers, and data mining tools) other than the software\n    or search agents provided by deal.ai\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: null\n  content_signals: null\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://home.deal.ai\n"
source_yaml_url: https://artifacts.apis.io/dealai/ai-preferences/dealai-ai-preferences.yml
stated_fields:
- ai_use
- agent_actions
summary_line: 2 quoted statements, read from Deal.ai's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Artificial Intelligence
- Marketing
- Content
- Software-as-a-Service
- Platform
---
