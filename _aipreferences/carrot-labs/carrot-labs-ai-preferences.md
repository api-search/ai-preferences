---
claim_count: 3
description: ''
doc:
  agent_actions:
    stance: conditional
    text: use automated means to access the Services in a manner not authorized by the Documentation.
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: allowed
    text: Some features use hosted machine-learning models to answer questions, analyze permitted inputs, or generate recommendations.
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: https://superpenguin.ai/llms.txt
    x-probed: https://superpenguin.ai
  train_ai:
    stance: conditional
    text: We will not use Customer Data to train a general-purpose machine-learning model unless Customer expressly opts in.
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Carrot Labs
provenance_date: '2026-11-09'
provider_name: Carrot Labs
provider_slug: carrot-labs
slug: carrot-labs-ai-preferences
source_date: '2026-11-09'
source_filename: carrot-labs-ai-preferences.yml
source_heading: AI Preferences
source_page: https://superpenguin.ai/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Carrot Labs\naid: carrot-labs\nurl: https://superpenguin.ai/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: conditional\n  text: We will not use Customer Data to train a general-purpose machine-learning model unless Customer expressly\n    opts in.\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: allowed\n  text: Some features use hosted machine-learning models to answer questions, analyze permitted inputs, or generate\n    recommendations.\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: conditional\n  text: use automated means to access the Services\
  \ in a manner not authorized by the Documentation.\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://superpenguin.ai/llms.txt\n  x-probed: https://superpenguin.ai\n"
source_yaml_url: https://artifacts.apis.io/carrot-labs/ai-preferences/carrot-labs-ai-preferences.yml
stated_fields:
- train_ai
- ai_use
- agent_actions
summary_line: 3 quoted statements, read from Carrot Labs's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Artificial Intelligence
- FinOps
- AIOps
- Cost Management
- LLM
- Observability
- Developer Tools
---
