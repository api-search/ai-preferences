---
claim_count: 4
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: (n) accesses the Services by any automated means other than interfaces we make available for that purpose
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: allowed
    text: The AI Features use both Pave's own models and pre-trained foundation models made available by third-party providers
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: https://www.pave.com/llms.txt
    x-probed: https://www.pave.com
  train_ai:
    stance: conditional
    text: to develop, train and improve Pave's own machine learning models using de-identified and aggregated data, in each case as described in our Privacy Policy
  train_genai:
    stance: prohibited
    text: We do not use your Inputs or Outputs to train, re-train or fine-tune generative AI models.
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Pave
provenance_date: '2026-11-10'
provider_name: Pave
provider_slug: pave
slug: pave-ai-preferences
source_date: '2026-11-10'
source_filename: pave-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.pave.com/company/legal/terms-of-use
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Pave\naid: pave\nurl: https://www.pave.com/company/legal/terms-of-use\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: conditional\n  text: to develop, train and improve Pave's own machine learning models using de-identified and aggregated data,\n    in each case as described in our Privacy Policy\ntrain_genai:\n  stance: prohibited\n  text: We do not use your Inputs or Outputs to train, re-train or fine-tune generative AI models.\nai_use:\n  stance: allowed\n  text: The AI Features use both Pave's own models and pre-trained foundation models made available by third-party\n    providers\nagent_onboarding:\n\
  \  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: (n) accesses the Services by any automated means other than interfaces we make available for that purpose\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://www.pave.com/llms.txt\n  x-probed: https://www.pave.com\n"
source_yaml_url: https://artifacts.apis.io/pave/ai-preferences/pave-ai-preferences.yml
stated_fields:
- train_ai
- train_genai
- ai_use
- agent_actions
summary_line: 4 quoted statements, read from Pave's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Compensation
- Human Resources
- Compensation Benchmarking
- Market Data
- People Analytics
- Total Rewards
---
