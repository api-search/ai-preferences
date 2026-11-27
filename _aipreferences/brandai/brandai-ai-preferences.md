---
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: use any automated or non-automated means to access the Service for “scraping” (except that public search engines may use spiders to create searchable indices of public materials, only as specified in the robots.txt file)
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
    x-probed: https://brand.ai
  train_ai:
    stance: prohibited
    text: we will not use your User Content or Output to train or fine-tune any artificial intelligence or machine-learning model, except to the extent we have expressly agreed otherwise in writing
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Brand.ai
provenance_date: '2026-11-09'
provider_name: Brand.ai
provider_slug: brandai
slug: brandai-ai-preferences
source_date: '2026-11-09'
source_filename: brandai-ai-preferences.yml
source_heading: AI Preferences
source_page: https://brand.ai/legal/terms/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Brand.ai\naid: brandai\nurl: https://brand.ai/legal/terms/\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\n  truncated: true\ntrain_ai:\n  stance: prohibited\n  text: we will not use your User Content or Output to train or fine-tune any artificial intelligence or machine-learning\n    model, except to the extent we have expressly agreed otherwise in writing\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: use any automated or non-automated means to access the Service for “scraping” (except\
  \ that public search\n    engines may use spiders to create searchable indices of public materials, only as specified in the robots.txt\n    file)\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://brand.ai\n"
source_yaml_url: https://artifacts.apis.io/brandai/ai-preferences/brandai-ai-preferences.yml
stated_fields:
- train_ai
- agent_actions
summary_line: 2 quoted statements, read from Brand.ai's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Brand Management
- Artificial Intelligence
- Marketing
- Software-as-a-Service
- Brand Operating System
- AI Agents
- Design
- MCP
- Brand Governance
- Brand Intelligence
---
