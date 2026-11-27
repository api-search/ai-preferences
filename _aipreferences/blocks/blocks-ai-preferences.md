---
claim_count: 5
description: ''
doc:
  agent_actions:
    stance: conditional
    text: All critical actions operate with a human-in-the-loop for verification, unless specific automations are explicitly authorized by the Member.
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: allowed
    text: Member grants Blocks full discretionary authority to purchase and manage new Commitments on Member's behalf automatically, without requiring individual transaction approval from Member.
  ai_use:
    stance: allowed
    text: Blocks provides optimization insights including via the "Major Tom" AI engine
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: null
    x-probed: https://blocks.cloud
  train_ai:
    stance: prohibited
    text: Blocks does not use Customer Data, including Customer's billing and cost data, to train, fine-tune or evaluate any AI model.
  train_genai:
    stance: prohibited
    text: Blocks does not use Customer Data, including Customer's billing and cost data, to train, fine-tune or evaluate any AI model.
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Blocks
provenance_date: '2026-11-09'
provider_name: Blocks
provider_slug: blocks
slug: blocks-ai-preferences
source_date: '2026-11-09'
source_filename: blocks-ai-preferences.yml
source_heading: AI Preferences
source_page: https://blocks.cloud/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Blocks\naid: blocks\nurl: https://blocks.cloud/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: Blocks does not use Customer Data, including Customer's billing and cost data, to train, fine-tune or evaluate\n    any AI model.\ntrain_genai:\n  stance: prohibited\n  text: Blocks does not use Customer Data, including Customer's billing and cost data, to train, fine-tune or evaluate\n    any AI model.\nai_use:\n  stance: allowed\n  text: Blocks provides optimization insights including via the \"Major Tom\" AI engine\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n\
  \  stance: conditional\n  text: All critical actions operate with a human-in-the-loop for verification, unless specific automations are\n    explicitly authorized by the Member.\nagent_purchases:\n  stance: allowed\n  text: Member grants Blocks full discretionary authority to purchase and manage new Commitments on Member's behalf\n    automatically, without requiring individual transaction approval from Member.\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://blocks.cloud\n"
source_yaml_url: https://artifacts.apis.io/blocks/ai-preferences/blocks-ai-preferences.yml
stated_fields:
- train_ai
- train_genai
- ai_use
- agent_actions
- agent_purchases
summary_line: 5 quoted statements, read from Blocks's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Cloud
- Amazon Web Services
- Cost Optimization
- FinOps
- DevOps
- Security
- Artificial Intelligence
---
