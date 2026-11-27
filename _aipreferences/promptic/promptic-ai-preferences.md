---
claim_count: 4
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: Attempt unauthorized access, probing, scanning, scraping, credential abuse, or security testing without written permission.
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: conditional
    text: Promptic may send Customer Content to AI model providers selected or configured for an AI application, experiment, evaluation, trace analysis, or other AI feature.
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: https://promptic.eu/llms.txt
    x-probed: https://promptic.eu
  train_ai:
    stance: prohibited
    text: Promptic does not use Customer Content to train foundation models or build generalized model datasets unless separately agreed in writing.
  train_genai:
    stance: prohibited
    text: Promptic does not use Customer Content to train foundation models or build generalized model datasets unless separately agreed in writing.
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Promptic
provenance_date: '2026-11-10'
provider_name: Promptic
provider_slug: promptic
slug: promptic-ai-preferences
source_date: '2026-11-10'
source_filename: promptic-ai-preferences.yml
source_heading: AI Preferences
source_page: https://promptic.eu/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Promptic\naid: promptic\nurl: https://promptic.eu/terms\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: Promptic does not use Customer Content to train foundation models or build generalized model datasets unless\n    separately agreed in writing.\ntrain_genai:\n  stance: prohibited\n  text: Promptic does not use Customer Content to train foundation models or build generalized model datasets unless\n    separately agreed in writing.\nai_use:\n  stance: conditional\n  text: Promptic may send Customer Content to AI model providers selected or configured for an AI application, experiment,\n\
  \    evaluation, trace analysis, or other AI feature.\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: Attempt unauthorized access, probing, scanning, scraping, credential abuse, or security testing without\n    written permission.\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://promptic.eu/llms.txt\n  x-probed: https://promptic.eu\n"
source_yaml_url: https://artifacts.apis.io/promptic/ai-preferences/promptic-ai-preferences.yml
stated_fields:
- train_ai
- train_genai
- ai_use
- agent_actions
summary_line: 4 quoted statements, read from Promptic's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Artificial Intelligence
- Optimization
- Enterprise
- LLM
---
