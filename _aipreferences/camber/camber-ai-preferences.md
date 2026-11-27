---
claim_count: 1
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
    stance: unstated
    text: null
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: null
    x-probed: https://www.camber.health
  train_ai:
    stance: conditional
    text: Camber may use Customer Data that is anonymized or de-identified to develop, train or improve artificial intelligence or machine learning models that are or may become part of Camber's products or services to the extent permitted by HIPAA and applicable privacy laws.
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Camber
provenance_date: '2026-11-09'
provider_name: Camber
provider_slug: camber
slug: camber-ai-preferences
source_date: '2026-11-09'
source_filename: camber-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.camber.health/terms-of-service
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Camber\naid: camber\nurl: https://www.camber.health/terms-of-service\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: conditional\n  text: Camber may use Customer Data that is anonymized or de-identified to develop, train or improve artificial\n    intelligence or machine learning models that are or may become part of Camber's products or services to the\n    extent permitted by HIPAA and applicable privacy laws.\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: unstated\n  text: null\n\
  agent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://www.camber.health\n"
source_yaml_url: https://artifacts.apis.io/camber/ai-preferences/camber-ai-preferences.yml
stated_fields:
- train_ai
summary_line: 1 quoted statement, read from Camber's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Health
- Healthcare
- Revenue Cycle Management
- Medical Billing
- Claims
- Behavioral Health
- Health Tech
---
