---
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: use any deep-link, page-scrape, robot, spider, or other automatic device, program, algorithm or methodology, or any similar or equivalent manual process, to access, acquire, copy or monitor any portion of the Services or any Content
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
    llms_txt_url: https://www.eclinicalworks.com/llms.txt
    x-probed: https://www.eclinicalworks.com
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
name: eClinicalWorks
provenance_date: '2026-11-09'
provider_name: eClinicalWorks
provider_slug: eclinicalworks
slug: eclinicalworks-ai-preferences
source_date: '2026-11-09'
source_filename: eclinicalworks-ai-preferences.yml
source_heading: AI Preferences
source_page: https://request.eclinicalworks.com/privacy/terms.php
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: eClinicalWorks\naid: eclinicalworks\nurl: https://request.eclinicalworks.com/privacy/terms.php\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: use any deep-link, page-scrape, robot, spider, or other automatic device, program, algorithm or methodology,\n    or any similar or equivalent manual process, to access, acquire, copy or monitor any portion of the Services\n    or any Content\nagent_purchases:\n\
  \  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://www.eclinicalworks.com/llms.txt\n  x-probed: https://www.eclinicalworks.com\n"
source_yaml_url: https://artifacts.apis.io/eclinicalworks/ai-preferences/eclinicalworks-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from eClinicalWorks's own page on 2026-11-09.
synthetic: false
tags:
- Electronic Health Records
- FHIR
- Healthcare
- Practice Management
- Clinical Data
- Health Information Exchange
- Patient Data
- Appointments
- Billing
- SMART on FHIR
- US Core
- USCDI
- Bulk Data
- Remote Patient Monitoring
- Interoperability
- ONC Certified
- CDS Hooks
- healow
---
