---
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: use any high volume automatic, electronic or manual process to access, search or harvest information from the Services (including without limitation robots, spiders or scripts)
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: conditional
    text: Bench leverages Artificial Intelligence (AI) and Machine Learning (ML) tools to enhance the delivery of Services. AI/ ML tools may assist in organizing, analyzing, and processing Customer Data
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: null
    x-probed: https://www.bench.co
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
name: Bench
provenance_date: '2026-11-09'
provider_name: Bench
provider_slug: bench
slug: bench-ai-preferences
source_date: '2026-11-09'
source_filename: bench-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.bench.co/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Bench\naid: bench\nurl: https://www.bench.co/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\n  truncated: true\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: conditional\n  text: Bench leverages Artificial Intelligence (AI) and Machine Learning (ML) tools to enhance the delivery of\n    Services. AI/ ML tools may assist in organizing, analyzing, and processing Customer Data\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: use any high volume automatic, electronic or manual process to access, search or harvest\
  \ information from\n    the Services (including without limitation robots, spiders or scripts)\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://www.bench.co\n"
source_yaml_url: https://artifacts.apis.io/bench/ai-preferences/bench-ai-preferences.yml
stated_fields:
- ai_use
- agent_actions
summary_line: 2 quoted statements, read from Bench's own page on 2026-11-09.
synthetic: false
tags:
- Accounting
- Bookkeeping
- Small Business
- Software-as-a-Service
- Finance
---
