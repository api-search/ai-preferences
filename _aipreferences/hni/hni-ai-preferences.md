---
claim_count: 4
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: Use any robot, spider, or other automatic device, process, or means to access the Website for any purpose, including monitoring or copying any of the material on the Website.
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: allowed
    text: The Chatbot may be powered by a third‑party artificial intelligence service provider.
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: null
    x-probed: https://www.hnicorp.com
  train_ai:
    stance: prohibited
    text: We do not permit the provider to use your Chatbot content to train or improve generalized models for others.
  train_genai:
    stance: prohibited
    text: We do not permit the provider to use your Chatbot content to train or improve generalized models for others.
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: HNI
provenance_date: '2026-11-09'
provider_name: HNI
provider_slug: hni
slug: hni-ai-preferences
source_date: '2026-11-09'
source_filename: hni-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.hnicorp.com/terms-of-use
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: HNI\naid: hni\nurl: https://www.hnicorp.com/terms-of-use\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: We do not permit the provider to use your Chatbot content to train or improve generalized models for others.\ntrain_genai:\n  stance: prohibited\n  text: We do not permit the provider to use your Chatbot content to train or improve generalized models for others.\nai_use:\n  stance: allowed\n  text: The Chatbot may be powered by a third‑party artificial intelligence service provider.\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: Use\
  \ any robot, spider, or other automatic device, process, or means to access the Website for any purpose,\n    including monitoring or copying any of the material on the Website.\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://www.hnicorp.com\n"
source_yaml_url: https://artifacts.apis.io/hni/ai-preferences/hni-ai-preferences.yml
stated_fields:
- train_ai
- train_genai
- ai_use
- agent_actions
summary_line: 4 quoted statements, read from HNI's own page on 2026-11-09.
synthetic: false
tags:
- Fortune 1000
- Manufacturing
- Office Furniture
- Workplace
- Building Products
- Hearth
- Retail
- E-Commerce
- Agentic Commerce
- MCP
---
