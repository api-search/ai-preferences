---
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: unstated
    text: null
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: conditional
    text: If you enable integrations or select third party model providers on the Services, you authorize us to share Your Content with those providers to the extent needed to provide the Services to you.
  signals:
    ai_txt_url: null
    aipref_header: null
    content_signals: null
    llms_txt_url: null
    x-probed: https://www.symbolica.ai
  train_ai:
    stance: allowed
    text: to provide, maintain, secure, improve, and support the Service (including to train our models)
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Symbolica
provenance_date: '2026-11-10'
provider_name: Symbolica
provider_slug: symbolica
slug: symbolica-ai-preferences
source_date: '2026-11-10'
source_filename: symbolica-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.symbolica.ai/terms/terms-of-use
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Symbolica\naid: symbolica\nurl: https://www.symbolica.ai/terms/terms-of-use\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: allowed\n  text: to provide, maintain, secure, improve, and support the Service (including to train our models)\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: conditional\n  text: If you enable integrations or select third party model providers on the Services, you authorize us to share\n    Your Content with those providers to the extent needed to provide the Services to you.\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: unstated\n\
  \  text: null\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: null\n  content_signals: null\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://www.symbolica.ai\n"
source_yaml_url: https://artifacts.apis.io/symbolica/ai-preferences/symbolica-ai-preferences.yml
stated_fields:
- train_ai
- ai_use
summary_line: 2 quoted statements, read from Symbolica's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Artificial Intelligence
- Agents
- AI Agents
- SDK
- Developer Tools
- LLM
- Machine Learning
---
