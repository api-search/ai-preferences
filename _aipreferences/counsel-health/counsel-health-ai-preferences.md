---
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: use any robot, spider, service search/retrieval application, or other automated device, process or means to access, retrieve, scrape, or index the Service or any Content of the Service;
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: allowed
    text: Certain parts of the Services use artificial intelligence programs and technologies (“AI Technology”) designed to offer instant personalized answers to your questions about health.
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: true
    llms_txt_url: null
    x-probed: https://www.counselhealth.com
  train_ai:
    stance: unstated
    text: null
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Counsel Health
provenance_date: '2026-11-09'
provider_name: Counsel Health
provider_slug: counsel-health
slug: counsel-health-ai-preferences
source_date: '2026-11-09'
source_filename: counsel-health-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.counselhealth.com/terms-of-service
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Counsel Health\naid: counsel-health\nurl: https://www.counselhealth.com/terms-of-service\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: allowed\n  text: Certain parts of the Services use artificial intelligence programs and technologies (“AI Technology”) designed\n    to offer instant personalized answers to your questions about health.\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: use any robot, spider, service search/retrieval application, or other automated device,\
  \ process or means\n    to access, retrieve, scrape, or index the Service or any Content of the Service;\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: true\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://www.counselhealth.com\n"
source_yaml_url: https://artifacts.apis.io/counsel-health/ai-preferences/counsel-health-ai-preferences.yml
stated_fields:
- ai_use
- agent_actions
summary_line: 2 quoted statements, read from Counsel Health's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Life Sciences
- Healthcare
- Telehealth
- Primary Care
- Artificial Intelligence
- Embedded API
- Digital Health
---
