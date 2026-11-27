---
claim_count: 3
description: ''
doc:
  agent_actions:
    stance: conditional
    text: You are solely responsible for (1) the actions and outcomes of those actions performed by any Agentic AI Features
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: allowed
    text: Your access to and use of any AI Features is subject to compliance with this Agreement
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: null
    x-probed: https://accelerant.ai
  train_ai:
    stance: prohibited
    text: You will not use any Output (or any AI Features) to develop, train, or improve other artificial intelligence models provided.
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Accelerant
provenance_date: '2026-11-09'
provider_name: Accelerant
provider_slug: accelerant
slug: accelerant-ai-preferences
source_date: '2026-11-09'
source_filename: accelerant-ai-preferences.yml
source_heading: AI Preferences
source_page: https://accelerant.ai/terms-and-conditions/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Accelerant\naid: accelerant\nurl: https://accelerant.ai/terms-and-conditions/\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: You will not use any Output (or any AI Features) to develop, train, or improve other artificial intelligence\n    models provided.\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: allowed\n  text: Your access to and use of any AI Features is subject to compliance with this Agreement\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: conditional\n  text: You are solely responsible for (1) the actions and outcomes of\
  \ those actions performed by any Agentic AI\n    Features\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://accelerant.ai\n"
source_yaml_url: https://artifacts.apis.io/accelerant/ai-preferences/accelerant-ai-preferences.yml
stated_fields:
- train_ai
- ai_use
- agent_actions
summary_line: 3 quoted statements, read from Accelerant's own page on 2026-11-09.
synthetic: false
tags:
- Insurance
- Insurtech
- Specialty Insurance
- Underwriting
- Risk Management
- Reinsurance
- Marketplace
- Risk Scoring
- Financial Services
- Artificial Intelligence
---
