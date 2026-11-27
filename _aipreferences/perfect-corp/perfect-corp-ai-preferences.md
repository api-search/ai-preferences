---
api_specs:
- filename: perfect-corp-s2s-api-openapi.yml
  format: yaml
  label: Perfect Corp S2s API
  slug: perfect-corp-s2s-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/perfect-corp/openapi/perfect-corp-s2s-api-openapi.yml
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: use any robot, spambot, spider, crawler, scraper or other automated means or interface not provided by us to access the Platform, Services and Perfect Console or to extract data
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
    llms_txt_url: https://www.perfectcorp.com/llms.txt
    x-probed: https://www.perfectcorp.com
  train_ai:
    stance: prohibited
    text: use the Service (directly or indirectly) to create datasets to train neural networks or create templates for third party photo editing services
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Perfect Corp
provenance_date: '2026-11-10'
provider_name: Perfect Corp
provider_slug: perfect-corp
slug: perfect-corp-ai-preferences
source_date: '2026-11-10'
source_filename: perfect-corp-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.perfectcorp.com/business/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Perfect Corp\naid: perfect-corp\nurl: https://www.perfectcorp.com/business/terms\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: use the Service (directly or indirectly) to create datasets to train neural networks or create templates\n    for third party photo editing services\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: use any robot, spambot, spider, crawler, scraper or other automated means or interface not provided by us\n    to access the\
  \ Platform, Services and Perfect Console or to extract data\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://www.perfectcorp.com/llms.txt\n  x-probed: https://www.perfectcorp.com\n"
source_yaml_url: https://artifacts.apis.io/perfect-corp/ai-preferences/perfect-corp-ai-preferences.yml
stated_fields:
- train_ai
- agent_actions
summary_line: 2 quoted statements, read from Perfect Corp's own page on 2026-11-10.
synthetic: false
tags:
- Beauty
- Skincare
- Cosmetics
- Fashion
- Apparel
- Jewelry
- Watches
- Hair
- Virtual Try-On
- Image Editing
- Generative AI
- Computer Vision
- Augmented Reality
- Visual Commerce
- Artificial Intelligence
- Machine Learning
- Video Generation
- skin-analysis
- MCP
- Agents
- Photo Editing
- Beauty Tech
- Retail
- ar-try-on
- A2A
---
