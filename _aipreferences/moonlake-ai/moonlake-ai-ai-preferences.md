---
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: Attempt to access or search the Services or download content from the Services using any engine, software, tool, agent, device or mechanism (including spiders, robots, crawlers, data mining tools or the like) other than the software and/or search agents provided by Moonlake or other generally available third-party web browsers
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
    content_signals: true
    llms_txt_url: null
    x-probed: https://moonlakeai.com
  train_ai:
    stance: prohibited
    text: You may not use Output or the Services to develop or have developed AI or machine learning models that compete with Moonlake
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: MoonLake AI
provenance_date: '2026-11-10'
provider_name: MoonLake AI
provider_slug: moonlake-ai
slug: moonlake-ai-ai-preferences
source_date: '2026-11-10'
source_filename: moonlake-ai-ai-preferences.yml
source_heading: AI Preferences
source_page: https://moonlakeai.com/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: MoonLake AI\naid: moonlake-ai\nurl: https://moonlakeai.com/terms\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: You may not use Output or the Services to develop or have developed AI or machine learning models that compete\n    with Moonlake\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: Attempt to access or search the Services or download content from the Services using any engine, software,\n    tool, agent, device or mechanism (including spiders,\
  \ robots, crawlers, data mining tools or the like) other\n    than the software and/or search agents provided by Moonlake or other generally available third-party web browsers\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: true\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://moonlakeai.com\n"
source_yaml_url: https://artifacts.apis.io/moonlake-ai/ai-preferences/moonlake-ai-ai-preferences.yml
stated_fields:
- train_ai
- agent_actions
summary_line: 2 quoted statements, read from MoonLake AI's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Artificial Intelligence
- World Models
- Simulation
- Embodied AI
- Robotics
- 3D Generation
- Digital Twin
- Synthetic Data
---
