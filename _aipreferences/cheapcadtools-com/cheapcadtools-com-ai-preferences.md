---
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: allowed
    text: You may use the service through our CAD add-ins, your own scripts or an AI agent, connected to your account through our device sign-in.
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
    llms_txt_url: https://cheapcadtools.com/llms.txt
    x-probed: https://cheapcadtools.com
  train_ai:
    stance: unstated
    text: null
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: CheapCADTools
provenance_date: '2026-11-09'
provider_name: CheapCADTools
provider_slug: cheapcadtools-com
slug: cheapcadtools-com-ai-preferences
source_date: '2026-11-09'
source_filename: cheapcadtools-com-ai-preferences.yml
source_heading: AI Preferences
source_page: https://cheapcadtools.com/terms/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: CheapCADTools\naid: cheapcadtools-com\nurl: https://cheapcadtools.com/terms/\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: allowed\n  text: You may use the service through our CAD add-ins, your own scripts or an AI agent, connected to your account\n    through our device sign-in.\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n \
  \ llms_txt_url: https://cheapcadtools.com/llms.txt\n  x-probed: https://cheapcadtools.com\n"
source_yaml_url: https://artifacts.apis.io/cheapcadtools-com/ai-preferences/cheapcadtools-com-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from CheapCADTools's own page on 2026-11-09.
synthetic: false
tags:
- CAD
- Engineering
- Tools
- Manufacturing
- Open Source
---
