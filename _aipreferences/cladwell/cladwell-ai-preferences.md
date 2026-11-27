---
claim_count: 4
description: ''
doc:
  agent_actions:
    stance: conditional
    text: scrape, crawl, copy, reverse engineer, or use automated means to access the Services except through an interface Cladwell expressly provides for that purpose
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: conditional
    text: This no-training promise does not prevent Cladwell or an approved provider from processing Your Content at inference time to deliver the feature you requested
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: https://cladwell.com/llms.txt
    x-probed: https://cladwell.com
  train_ai:
    stance: prohibited
    text: Cladwell will not use Your Content to train an AI or machine-learning model, and will not authorize a model provider to train on it.
  train_genai:
    stance: prohibited
    text: Cladwell will not use Your Content to train an AI or machine-learning model, and will not authorize a model provider to train on it.
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Cladwell
provenance_date: '2026-11-09'
provider_name: Cladwell
provider_slug: cladwell
slug: cladwell-ai-preferences
source_date: '2026-11-09'
source_filename: cladwell-ai-preferences.yml
source_heading: AI Preferences
source_page: https://cladwell.com/terms-of-service
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Cladwell\naid: cladwell\nurl: https://cladwell.com/terms-of-service\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: Cladwell will not use Your Content to train an AI or machine-learning model, and will not authorize a model\n    provider to train on it.\ntrain_genai:\n  stance: prohibited\n  text: Cladwell will not use Your Content to train an AI or machine-learning model, and will not authorize a model\n    provider to train on it.\nai_use:\n  stance: conditional\n  text: This no-training promise does not prevent Cladwell or an approved provider from processing Your Content\n    at inference\
  \ time to deliver the feature you requested\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: conditional\n  text: scrape, crawl, copy, reverse engineer, or use automated means to access the Services except through an interface\n    Cladwell expressly provides for that purpose\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://cladwell.com/llms.txt\n  x-probed: https://cladwell.com\n"
source_yaml_url: https://artifacts.apis.io/cladwell/ai-preferences/cladwell-ai-preferences.yml
stated_fields:
- train_ai
- train_genai
- ai_use
- agent_actions
summary_line: 4 quoted statements, read from Cladwell's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Fashion
- Wardrobe
- Sustainability
- Retail
- Consumer App
- AI Styling
---
