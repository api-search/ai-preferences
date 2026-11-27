---
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: conditional
    text: You will not automatically bypass any requests for human confirmation.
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
    llms_txt_url: https://deepmind.google/llms.txt
    x-probed: https://deepmind.google
  train_ai:
    stance: prohibited
    text: scrape or export any Google Maps Data; train on any Google Maps Data
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: DeepMind
provenance_date: '2026-11-09'
provider_name: DeepMind
provider_slug: deepmind
slug: deepmind-ai-preferences
source_date: '2026-11-09'
source_filename: deepmind-ai-preferences.yml
source_heading: AI Preferences
source_page: https://aistudio.google.com/docs/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: DeepMind\naid: deepmind\nurl: https://aistudio.google.com/docs/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: scrape or export any Google Maps Data; train on any Google Maps Data\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: conditional\n  text: You will not automatically bypass any requests for human confirmation.\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url:\
  \ https://deepmind.google/llms.txt\n  x-probed: https://deepmind.google\n"
source_yaml_url: https://artifacts.apis.io/deepmind/ai-preferences/deepmind-ai-preferences.yml
stated_fields:
- train_ai
- agent_actions
summary_line: 2 quoted statements, read from DeepMind's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Artificial Intelligence
- Machine Learning
- Foundation Models
- LLM
- Research
- Robotics
- Developer Tools
---
