---
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: conditional
    text: Websites that explicitly prohibit AI agent access in their terms of service or robots.txt files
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
    x-probed: https://ventrilo.ai
  train_ai:
    stance: conditional
    text: use Inputs/Outputs to train or improve an AI model without authorization
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Ventrilo.ai
provenance_date: '2026-11-10'
provider_name: Ventrilo.ai
provider_slug: ventrilo
slug: ventrilo-ai-preferences
source_date: '2026-11-10'
source_filename: ventrilo-ai-preferences.yml
source_heading: AI Preferences
source_page: https://ventrilo.ai/acceptable-use-policy
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Ventrilo.ai\naid: ventrilo\nurl: https://ventrilo.ai/acceptable-use-policy\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\n  sources:\n  - https://ventrilo.ai/acceptable-use-policy\n  - https://ventrilo.ai/terms-of-use\ntrain_ai:\n  stance: conditional\n  text: use Inputs/Outputs to train or improve an AI model without authorization\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: conditional\n  text: Websites that explicitly prohibit AI agent access in their terms of service or robots.txt files\nagent_purchases:\n\
  \  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://ventrilo.ai\n"
source_yaml_url: https://artifacts.apis.io/ventrilo/ai-preferences/ventrilo-ai-preferences.yml
stated_fields:
- train_ai
- agent_actions
summary_line: 2 quoted statements, read from Ventrilo.ai's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Artificial Intelligence
- AI Assistant
- Browser Extension
- Productivity
- Writing
- Chrome Extension
- San Francisco
---
