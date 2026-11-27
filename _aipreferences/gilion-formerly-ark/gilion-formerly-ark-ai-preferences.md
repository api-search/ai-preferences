---
claim_count: 3
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: including through prompts or instructions to the Platform (whether or not adversarial), prompt injection or high-volume automated queries.
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: allowed
    text: the Platform transmits Customer Data to AI Systems, including large language models and other machine learning models, in order to generate code, content, or other outputs.
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: null
    x-probed: https://www.gilion.com
  train_ai:
    stance: conditional
    text: Gilion or any of its Affiliates may also during the Term and thereafter without any limitation use Customer Data in de-identified or aggregated form to develop, improve, operate and support the Services and related offerings
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Gilion (formerly ArK)
provenance_date: '2026-11-09'
provider_name: Gilion (formerly ArK)
provider_slug: gilion-formerly-ark
slug: gilion-formerly-ark-ai-preferences
source_date: '2026-11-09'
source_filename: gilion-formerly-ark-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.gilion.com/terms/en-global-terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Gilion (formerly ArK)\naid: gilion-formerly-ark\nurl: https://www.gilion.com/terms/en-global-terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: conditional\n  text: Gilion or any of its Affiliates may also during the Term and thereafter without any limitation use Customer\n    Data in de-identified or aggregated form to develop, improve, operate and support the Services and related offerings\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: allowed\n  text: the Platform transmits Customer Data to AI Systems, including large language models and other machine learning\n    models, in order\
  \ to generate code, content, or other outputs.\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: including through prompts or instructions to the Platform (whether or not adversarial), prompt injection\n    or high-volume automated queries.\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://www.gilion.com\n"
source_yaml_url: https://artifacts.apis.io/gilion-formerly-ark/ai-preferences/gilion-formerly-ark-ai-preferences.yml
stated_fields:
- train_ai
- ai_use
- agent_actions
summary_line: 3 quoted statements, read from Gilion (formerly ArK)'s own page on 2026-11-09.
synthetic: false
tags:
- Company
- Fintech
- Financial Services
- Growth Financing
- Venture Debt
- Artificial Intelligence
- Investment
- Software-as-a-Service
---
