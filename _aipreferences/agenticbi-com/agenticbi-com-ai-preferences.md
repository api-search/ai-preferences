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
    text: Where you configure a BYO Key for a third-party model provider, you authorize us to transmit your prompts, instructions, and relevant Content to that provider on your behalf in order to fulfill your requests.
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: null
    x-probed: https://www.agenticbi.com
  train_ai:
    stance: conditional
    text: We will not use your Content to train generally available AI models except as expressly permitted by you or your applicable plan.
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Agentic BI
provenance_date: '2026-11-09'
provider_name: Agentic BI
provider_slug: agenticbi-com
slug: agenticbi-com-ai-preferences
source_date: '2026-11-09'
source_filename: agenticbi-com-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.agenticbi.com/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Agentic BI\naid: agenticbi-com\nurl: https://www.agenticbi.com/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: conditional\n  text: We will not use your Content to train generally available AI models except as expressly permitted by you\n    or your applicable plan.\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: conditional\n  text: Where you configure a BYO Key for a third-party model provider, you authorize us to transmit your prompts,\n    instructions, and relevant Content to that provider on your behalf in order to fulfill your requests.\nagent_onboarding:\n  stance: unstated\n\
  \  text: null\nagent_actions:\n  stance: unstated\n  text: null\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://www.agenticbi.com\n"
source_yaml_url: https://artifacts.apis.io/agenticbi-com/ai-preferences/agenticbi-com-ai-preferences.yml
stated_fields:
- train_ai
- ai_use
summary_line: 2 quoted statements, read from Agentic BI's own page on 2026-11-09.
synthetic: false
tags:
- Artificial Intelligence
- Analytics
- Business Intelligence
- Automation
- Software-as-a-Service
---
