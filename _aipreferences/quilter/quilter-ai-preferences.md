---
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: conditional
    text: Use any robot, spider, scraper or other automated means to access the Quilter Assets for any purpose without our express written permission;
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
    llms_txt_url: https://www.quilter.ai/llms.txt
    x-probed: https://www.quilter.ai
  train_ai:
    stance: allowed
    text: which for clarity includes the right to train Quilter’s underlying artificial intelligence models and algorithms of the Service
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Quilter
provenance_date: '2026-11-10'
provider_name: Quilter
provider_slug: quilter
slug: quilter-ai-preferences
source_date: '2026-11-10'
source_filename: quilter-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.quilter.ai/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Quilter\naid: quilter\nurl: https://www.quilter.ai/terms\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: allowed\n  text: which for clarity includes the right to train Quilter’s underlying artificial intelligence models and algorithms\n    of the Service\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: conditional\n  text: Use any robot, spider, scraper or other automated means to access the Quilter Assets for any purpose without\n    our express written permission;\nagent_purchases:\n\
  \  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://www.quilter.ai/llms.txt\n  x-probed: https://www.quilter.ai\n"
source_yaml_url: https://artifacts.apis.io/quilter/ai-preferences/quilter-ai-preferences.yml
stated_fields:
- train_ai
- agent_actions
summary_line: 2 quoted statements, read from Quilter's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Artificial Intelligence
- PCB Design
- EDA
- Electronics Design Automation
- Reinforcement Learning
- Hardware
- Automation
---
