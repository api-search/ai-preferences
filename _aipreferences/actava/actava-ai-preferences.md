---
api_specs:
- filename: actava-models-api-openapi.yml
  format: yaml
  label: Actava.ai Models API
  slug: actava-models-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/actava/openapi/actava-models-api-openapi.yml
- filename: actava-chat-completions-api-openapi.yml
  format: yaml
  label: Actava.ai Chat Completions API
  slug: actava-chat-completions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/actava/openapi/actava-chat-completions-api-openapi.yml
claim_count: 3
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: Automated access to the Site, including scraping, crawling, harvesting, or use of bots, except as expressly permitted by our robots.txt and applicable law.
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
    llms_txt_url: https://www.actava.ai/llms.txt
    x-probed: https://actava.ai
  train_ai:
    stance: prohibited
    text: Use of any portion of the Site or its content to train, fine-tune, evaluate, benchmark, or otherwise develop any artificial intelligence or machine learning model, dataset, or service
  train_genai:
    stance: prohibited
    text: Use of any portion of the Site or its content to train, fine-tune, evaluate, benchmark, or otherwise develop any artificial intelligence or machine learning model, dataset, or service
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Actava.ai
provenance_date: '2026-11-09'
provider_name: Actava.ai
provider_slug: actava
slug: actava-ai-preferences
source_date: '2026-11-09'
source_filename: actava-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.actava.ai/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Actava.ai\naid: actava\nurl: https://www.actava.ai/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: Use of any portion of the Site or its content to train, fine-tune, evaluate, benchmark, or otherwise develop\n    any artificial intelligence or machine learning model, dataset, or service\ntrain_genai:\n  stance: prohibited\n  text: Use of any portion of the Site or its content to train, fine-tune, evaluate, benchmark, or otherwise develop\n    any artificial intelligence or machine learning model, dataset, or service\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n\
  \  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: Automated access to the Site, including scraping, crawling, harvesting, or use of bots, except as expressly\n    permitted by our robots.txt and applicable law.\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://www.actava.ai/llms.txt\n  x-probed: https://actava.ai\n"
source_yaml_url: https://artifacts.apis.io/actava/ai-preferences/actava-ai-preferences.yml
stated_fields:
- train_ai
- train_genai
- agent_actions
summary_line: 3 quoted statements, read from Actava.ai's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Artificial Intelligence
- Healthcare
- Machine Learning
- Platform
---
