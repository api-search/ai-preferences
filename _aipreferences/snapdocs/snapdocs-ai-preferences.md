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
    text: You agree not to rely solely on AI-generated outputs from the Services or use the outputs as a substitute for professional advice.
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: null
    x-probed: https://snapdocs.com
  train_ai:
    stance: prohibited
    text: Snapdocs contractually restricts them from using data processed through the Services for their own independent model training or product development.
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Snapdocs
provenance_date: '2026-11-10'
provider_name: Snapdocs
provider_slug: snapdocs
slug: snapdocs-ai-preferences
source_date: '2026-11-10'
source_filename: snapdocs-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.snapdocs.com/tos
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Snapdocs\naid: snapdocs\nurl: https://www.snapdocs.com/tos\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\n  truncated: true\ntrain_ai:\n  stance: prohibited\n  text: Snapdocs contractually restricts them from using data processed through the Services for their own independent\n    model training or product development.\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: conditional\n  text: You agree not to rely solely on AI-generated outputs from the Services or use the outputs as a substitute\n    for professional advice.\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: unstated\n\
  \  text: null\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://snapdocs.com\n"
source_yaml_url: https://artifacts.apis.io/snapdocs/ai-preferences/snapdocs-ai-preferences.yml
stated_fields:
- train_ai
- ai_use
summary_line: 2 quoted statements, read from Snapdocs's own page on 2026-11-10.
synthetic: false
tags:
- Company
- PropTech
- Mortgage
- Real Estate
- Fintech
- E Closing
- Title and Settlement
- Notary
---
