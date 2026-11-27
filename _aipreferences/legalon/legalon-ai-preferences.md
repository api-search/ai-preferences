---
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: Use any robot or spider to monitor or copy content without authorization.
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
    x-probed: https://www.legalontech.com
  train_ai:
    stance: prohibited
    text: copy, frame, mirror, data-mine, scrape, crawl, spider, or harvest the Services or Service Data (including for the purpose of training AI/ML models) except as expressly permitted
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: LegalOn
provenance_date: '2026-11-09'
provider_name: LegalOn
provider_slug: legalon
slug: legalon-ai-preferences
source_date: '2026-11-09'
source_filename: legalon-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.legalontech.com/terms-and-conditions
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: LegalOn\naid: legalon\nurl: https://www.legalontech.com/terms-and-conditions\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\n  truncated: true\ntrain_ai:\n  stance: prohibited\n  text: copy, frame, mirror, data-mine, scrape, crawl, spider, or harvest the Services or Service Data (including\n    for the purpose of training AI/ML models) except as expressly permitted\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: Use any robot or spider to monitor or copy content without authorization.\n\
  agent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://www.legalontech.com\n"
source_yaml_url: https://artifacts.apis.io/legalon/ai-preferences/legalon-ai-preferences.yml
stated_fields:
- train_ai
- agent_actions
summary_line: 2 quoted statements, read from LegalOn's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Technology
- Legal
- Legal Tech
- Contracts
- Contract Management
- Contract Lifecycle Management
- Artificial Intelligence
- Document Management
- Compliance
- Governance
- Software-as-a-Service
- Japan
---
