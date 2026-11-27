---
claim_count: 3
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: use any robot, spider, crawlers, scraper, or other automatic device, process, software or queries that intercepts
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
    llms_txt_url: https://bind.ai/llms.txt
    x-probed: https://bind.ai
  train_ai:
    stance: prohibited
    text: WE DO NOT USE CUSTOMER DATA OR ANY DATA PROVIDED THROUGH THE SERVICES TO DEVELOP, IMPROVE, OR TRAIN GENERALIZED ARTIFICIAL INTELLIGENCE OR MACHINE LEARNING MODELS.
  train_genai:
    stance: prohibited
    text: WE DO NOT USE CUSTOMER DATA OR ANY DATA PROVIDED THROUGH THE SERVICES TO DEVELOP, IMPROVE, OR TRAIN GENERALIZED ARTIFICIAL INTELLIGENCE OR MACHINE LEARNING MODELS.
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Bind AI
provenance_date: '2026-11-09'
provider_name: Bind AI
provider_slug: bind-ai
slug: bind-ai-ai-preferences
source_date: '2026-11-09'
source_filename: bind-ai-ai-preferences.yml
source_heading: AI Preferences
source_page: https://bind.ai/terms-conditions
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Bind AI\naid: bind-ai\nurl: https://bind.ai/terms-conditions\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: WE DO NOT USE CUSTOMER DATA OR ANY DATA PROVIDED THROUGH THE SERVICES TO DEVELOP, IMPROVE, OR TRAIN GENERALIZED\n    ARTIFICIAL INTELLIGENCE OR MACHINE LEARNING MODELS.\ntrain_genai:\n  stance: prohibited\n  text: WE DO NOT USE CUSTOMER DATA OR ANY DATA PROVIDED THROUGH THE SERVICES TO DEVELOP, IMPROVE, OR TRAIN GENERALIZED\n    ARTIFICIAL INTELLIGENCE OR MACHINE LEARNING MODELS.\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n\
  \  stance: prohibited\n  text: use any robot, spider, crawlers, scraper, or other automatic device, process, software or queries that intercepts\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://bind.ai/llms.txt\n  x-probed: https://bind.ai\n"
source_yaml_url: https://artifacts.apis.io/bind-ai/ai-preferences/bind-ai-ai-preferences.yml
stated_fields:
- train_ai
- train_genai
- agent_actions
summary_line: 3 quoted statements, read from Bind AI's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Insurance
- Artificial Intelligence
- Brokerage
- Automation
- Software-as-a-Service
---
