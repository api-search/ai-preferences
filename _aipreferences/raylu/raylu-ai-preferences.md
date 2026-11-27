---
claim_count: 3
description: ''
doc:
  agent_actions:
    stance: conditional
    text: You also agree not to access the Site or its content by automated means — including scraping, crawling, harvesting, or bulk extraction — or to use any Site or Services content to train, fine-tune, or benchmark any machine learning or artificial intelligence system, in each case without our prior written consent.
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
    x-probed: https://raylu.ai
  train_ai:
    stance: conditional
    text: to use any Site or Services content to train, fine-tune, or benchmark any machine learning or artificial intelligence system, in each case without our prior written consent
  train_genai:
    stance: conditional
    text: to use any Site or Services content to train, fine-tune, or benchmark any machine learning or artificial intelligence system, in each case without our prior written consent
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Raylu
provenance_date: '2026-11-10'
provider_name: Raylu
provider_slug: raylu
slug: raylu-ai-preferences
source_date: '2026-11-10'
source_filename: raylu-ai-preferences.yml
source_heading: AI Preferences
source_page: https://raylu.ai/company/terms-of-service
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Raylu\naid: raylu\nurl: https://raylu.ai/company/terms-of-service\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: conditional\n  text: to use any Site or Services content to train, fine-tune, or benchmark any machine learning or artificial\n    intelligence system, in each case without our prior written consent\ntrain_genai:\n  stance: conditional\n  text: to use any Site or Services content to train, fine-tune, or benchmark any machine learning or artificial\n    intelligence system, in each case without our prior written consent\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n\
  \  text: null\nagent_actions:\n  stance: conditional\n  text: You also agree not to access the Site or its content by automated means — including scraping, crawling,\n    harvesting, or bulk extraction — or to use any Site or Services content to train, fine-tune, or benchmark any\n    machine learning or artificial intelligence system, in each case without our prior written consent.\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://raylu.ai\n"
source_yaml_url: https://artifacts.apis.io/raylu/ai-preferences/raylu-ai-preferences.yml
stated_fields:
- train_ai
- train_genai
- agent_actions
summary_line: 3 quoted statements, read from Raylu's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Artificial Intelligence
- Private Markets
- Investment
- Origination
---
