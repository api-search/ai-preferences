---
claim_count: 3
description: ''
doc:
  agent_actions:
    stance: conditional
    text: By enabling features that include AI Actions, Customer authorizes the execution of AI Actions within Customer's account in accordance with Customer's configuration settings
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: allowed
    text: Subject to the rights and licenses granted in this Agreement, Input will be used by AI Tools to generate Output.
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: null
    x-probed: https://www.youraspire.com
  train_ai:
    stance: conditional
    text: (1) use Output or any data derived from the AI Tools to develop, train, improve, or benchmark any AI model, system, or technology that competes with the Service or the AI Tools
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Aspire (Powered by MindCloud)
provenance_date: '2026-11-09'
provider_name: Aspire (Powered by MindCloud)
provider_slug: aspire-software
slug: aspire-software-ai-preferences
source_date: '2026-11-09'
source_filename: aspire-software-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.youraspire.com/legal/terms-of-service
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Aspire (Powered by MindCloud)\naid: aspire-software\nurl: https://www.youraspire.com/legal/terms-of-service\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\n  truncated: true\ntrain_ai:\n  stance: conditional\n  text: (1) use Output or any data derived from the AI Tools to develop, train, improve, or benchmark any AI model,\n    system, or technology that competes with the Service or the AI Tools\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: allowed\n  text: Subject to the rights and licenses granted in this Agreement, Input will be used by AI Tools to generate\n    Output.\nagent_onboarding:\n  stance: unstated\n\
  \  text: null\nagent_actions:\n  stance: conditional\n  text: By enabling features that include AI Actions, Customer authorizes the execution of AI Actions within Customer's\n    account in accordance with Customer's configuration settings\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://www.youraspire.com\n"
source_yaml_url: https://artifacts.apis.io/aspire-software/ai-preferences/aspire-software-ai-preferences.yml
stated_fields:
- train_ai
- ai_use
- agent_actions
summary_line: 3 quoted statements, read from Aspire (Powered by MindCloud)'s own page on 2026-11-09.
synthetic: false
tags:
- Company
- Field Service Management
- Software
- Automation
- Landscaping
---
