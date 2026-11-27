---
claim_count: 3
description: ''
doc:
  agent_actions:
    stance: conditional
    text: Access Laurel through automated means, except through the connectors we offer, used for your own shopping.
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: conditional
    text: You can connect Laurel to an AI assistant. You choose to do this, and the assistant acts for you.
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: true
    llms_txt_url: null
    x-probed: https://checklaurel.com
  train_ai:
    stance: prohibited
    text: Use Laurel's content to train, fine-tune, evaluate or ground an AI model
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Laurel
provenance_date: '2026-11-09'
provider_name: Laurel
provider_slug: checklaurel-com
slug: checklaurel-com-ai-preferences
source_date: '2026-11-09'
source_filename: checklaurel-com-ai-preferences.yml
source_heading: AI Preferences
source_page: https://checklaurel.com/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Laurel\naid: checklaurel-com\nurl: https://checklaurel.com/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: Use Laurel's content to train, fine-tune, evaluate or ground an AI model\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: conditional\n  text: You can connect Laurel to an AI assistant. You choose to do this, and the assistant acts for you.\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: conditional\n  text: Access Laurel through automated means, except through the connectors we offer, used for your own shopping.\nagent_purchases:\n\
  \  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: true\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://checklaurel.com\n"
source_yaml_url: https://artifacts.apis.io/checklaurel-com/ai-preferences/checklaurel-com-ai-preferences.yml
stated_fields:
- train_ai
- ai_use
- agent_actions
summary_line: 3 quoted statements, read from Laurel's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Consumer Products
- E-Commerce
- Product Discovery
- Low Tox
- Sustainability
- MCP
- Shopping
---
