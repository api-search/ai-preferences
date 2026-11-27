---
claim_count: 4
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: Attempt to access or search the Services or download content from the Services using any engine, software, tool, agent, device or mechanism (including spiders, robots, crawlers, data mining tools or the like) other than the software and/or search agents provided by Bezi or other generally available third-party web browsers
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: conditional
    text: we may share your User Materials with third party services to perform the AI Functions
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: https://www.bezi.com/llms.txt
    x-probed: https://www.bezi.com
  train_ai:
    stance: conditional
    text: While we do not use your User Materials to train, develop, enhance or improve any large language models or other foundational models of our own or of any third parties, we may nonetheless use anonymized, aggregate usage and system data from the Services and AI Functions for any business purpose.
  train_genai:
    stance: prohibited
    text: While we do not use your User Materials to train, develop, enhance or improve any large language models or other foundational models of our own or of any third parties
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Bezi
provenance_date: '2026-11-09'
provider_name: Bezi
provider_slug: bezi
slug: bezi-ai-preferences
source_date: '2026-11-09'
source_filename: bezi-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.bezi.com/terms-of-service
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Bezi\naid: bezi\nurl: https://www.bezi.com/terms-of-service\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: conditional\n  text: While we do not use your User Materials to train, develop, enhance or improve any large language models\n    or other foundational models of our own or of any third parties, we may nonetheless use anonymized, aggregate\n    usage and system data from the Services and AI Functions for any business purpose.\ntrain_genai:\n  stance: prohibited\n  text: While we do not use your User Materials to train, develop, enhance or improve any large language models\n    or other foundational\
  \ models of our own or of any third parties\nai_use:\n  stance: conditional\n  text: we may share your User Materials with third party services to perform the AI Functions\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: Attempt to access or search the Services or download content from the Services using any engine, software,\n    tool, agent, device or mechanism (including spiders, robots, crawlers, data mining tools or the like) other\n    than the software and/or search agents provided by Bezi or other generally available third-party web browsers\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://www.bezi.com/llms.txt\n  x-probed: https://www.bezi.com\n"
source_yaml_url: https://artifacts.apis.io/bezi/ai-preferences/bezi-ai-preferences.yml
stated_fields:
- train_ai
- train_genai
- ai_use
- agent_actions
summary_line: 4 quoted statements, read from Bezi's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Artificial Intelligence
- Game Development
- Unity
- Developer Tools
- AI Agents
- Coding Assistant
---
