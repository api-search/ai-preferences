---
claim_count: 3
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
    stance: allowed
    text: Cuevr AI assists with qualification, writing and analysis.
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: true
    llms_txt_url: https://www.cuevr.com/llms.txt
    x-probed: https://www.cuevr.com
  train_ai:
    stance: prohibited
    text: Aetherly does not use the Customer’s Content to train any model.
  train_genai:
    stance: prohibited
    text: Aetherly does not use the Customer’s Content to train any model.
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Cuevr
provenance_date: '2026-11-09'
provider_name: Cuevr
provider_slug: cuevr-com
slug: cuevr-com-ai-preferences
source_date: '2026-11-09'
source_filename: cuevr-com-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.cuevr.com/cgv
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Cuevr\naid: cuevr-com\nurl: https://www.cuevr.com/cgv\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: Aetherly does not use the Customer’s Content to train any model.\ntrain_genai:\n  stance: prohibited\n  text: Aetherly does not use the Customer’s Content to train any model.\nai_use:\n  stance: allowed\n  text: Cuevr AI assists with qualification, writing and analysis.\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: unstated\n  text: null\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: true\n  ai_txt_url:\
  \ null\n  llms_txt_url: https://www.cuevr.com/llms.txt\n  x-probed: https://www.cuevr.com\n"
source_yaml_url: https://artifacts.apis.io/cuevr-com/ai-preferences/cuevr-com-ai-preferences.yml
stated_fields:
- train_ai
- train_genai
- ai_use
summary_line: 3 quoted statements, read from Cuevr's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Sales Proposals
- E-Signature
- RFP
- Sales Enablement
- Artificial Intelligence
- MCP
- Webhook
---
