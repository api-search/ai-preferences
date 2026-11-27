---
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: employ any automated or programmatic means to extract data or output from the Services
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
    x-probed: https://www.vesence.com
  train_ai:
    stance: prohibited
    text: Vesence will not use any Customer Data to train AI models, nor will it permit its subcontractors to do so, unless explicitly agreed in writing.
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Vesence
provenance_date: '2026-11-10'
provider_name: Vesence
provider_slug: vesence
slug: vesence-ai-preferences
source_date: '2026-11-10'
source_filename: vesence-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.vesence.com/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Vesence\naid: vesence\nurl: https://www.vesence.com/terms\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: Vesence will not use any Customer Data to train AI models, nor will it permit its subcontractors to do so,\n    unless explicitly agreed in writing.\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: employ any automated or programmatic means to extract data or output from the Services\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n\
  \  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://www.vesence.com\n"
source_yaml_url: https://artifacts.apis.io/vesence/ai-preferences/vesence-ai-preferences.yml
stated_fields:
- train_ai
- agent_actions
summary_line: 2 quoted statements, read from Vesence's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Artificial Intelligence
- AI Agents
- Legal Tech
- Professional Services
- Microsoft Office
- Document Automation
---
