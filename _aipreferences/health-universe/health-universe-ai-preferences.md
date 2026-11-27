---
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: attempt unauthorized access, scraping, automated extraction, or circumvention of access controls except as expressly approved in writing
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
    x-probed: https://www.healthuniverse.com
  train_ai:
    stance: conditional
    text: Health Universe may use, disclose, license, commercialize, and sell De-Identified Data for any lawful purpose, including to develop, train, test, validate, benchmark, and improve analytics, artificial intelligence, and machine learning models
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Health Universe
provenance_date: '2026-11-09'
provider_name: Health Universe
provider_slug: health-universe
slug: health-universe-ai-preferences
source_date: '2026-11-09'
source_filename: health-universe-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.healthuniverse.com/terms-of-service
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Health Universe\naid: health-universe\nurl: https://www.healthuniverse.com/terms-of-service\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: conditional\n  text: Health Universe may use, disclose, license, commercialize, and sell De-Identified Data for any lawful purpose,\n    including to develop, train, test, validate, benchmark, and improve analytics, artificial intelligence, and\n    machine learning models\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: attempt\
  \ unauthorized access, scraping, automated extraction, or circumvention of access controls except\n    as expressly approved in writing\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://www.healthuniverse.com\n"
source_yaml_url: https://artifacts.apis.io/health-universe/ai-preferences/health-universe-ai-preferences.yml
stated_fields:
- train_ai
- agent_actions
summary_line: 2 quoted statements, read from Health Universe's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Healthcare
- Artificial Intelligence
- AI Agents
- Clinical
- Deployment
- FHIR
- A2A
- HIPAA
- Life Sciences
---
