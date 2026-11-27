---
claim_count: 1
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
    stance: unstated
    text: null
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: null
    x-probed: https://squint.ai
  train_ai:
    stance: conditional
    text: Squint will anonymize any Training Data that is used to train or fine-tune algorithmic models so that such Training Data cannot be traced back to Customer
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Squint
provenance_date: '2026-11-10'
provider_name: Squint
provider_slug: squint
slug: squint-ai-preferences
source_date: '2026-11-10'
source_filename: squint-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.squint.ai/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Squint\naid: squint\nurl: https://www.squint.ai/terms\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: conditional\n  text: Squint will anonymize any Training Data that is used to train or fine-tune algorithmic models so that such\n    Training Data cannot be traced back to Customer\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: unstated\n  text: null\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n \
  \ llms_txt_url: null\n  x-probed: https://squint.ai\n"
source_yaml_url: https://artifacts.apis.io/squint/ai-preferences/squint-ai-preferences.yml
stated_fields:
- train_ai
summary_line: 1 quoted statement, read from Squint's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Manufacturing Intelligence
- Industrial AI
- Frontline Operations
- Augmented Reality
- Knowledge Management
- Workflow Automation
---
