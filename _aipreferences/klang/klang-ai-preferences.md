---
claim_count: 3
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: automate spam, scams, phishing or manipulation
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: allowed
    text: LLM Driven Features are used to process gameplay context and Player input to generate output using an LLM System in the background.
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: null
    x-probed: https://www.klang-games.com
  train_ai:
    stance: allowed
    text: future training, fine-tuning, evaluation or improvement of AI models
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Klang Games
provenance_date: '2026-11-09'
provider_name: Klang Games
provider_slug: klang
slug: klang-ai-preferences
source_date: '2026-11-09'
source_filename: klang-ai-preferences.yml
source_heading: AI Preferences
source_page: https://seed.game/legal/terms-of-use
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Klang Games\naid: klang\nurl: https://seed.game/legal/terms-of-use\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\n  truncated: true\ntrain_ai:\n  stance: allowed\n  text: future training, fine-tuning, evaluation or improvement of AI models\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: allowed\n  text: LLM Driven Features are used to process gameplay context and Player input to generate output using an LLM\n    System in the background.\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: automate spam, scams, phishing or manipulation\nagent_purchases:\n  stance:\
  \ unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://www.klang-games.com\n"
source_yaml_url: https://artifacts.apis.io/klang/ai-preferences/klang-ai-preferences.yml
stated_fields:
- train_ai
- ai_use
- agent_actions
summary_line: 3 quoted statements, read from Klang Games's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Consumer
- Gaming
- Game Development
- MMO
- Simulation
- Entertainment
- Identity
- Berlin
---
