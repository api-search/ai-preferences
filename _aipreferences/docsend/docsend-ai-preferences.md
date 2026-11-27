---
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: Customer agrees not to access the Services by any means other than through the interface that is provided by DocSend for accessing the Services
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
    x-probed: https://www.docsend.com
  train_ai:
    stance: conditional
    text: 'DocSend may generate data that has been de-identified, anonymized and aggregated with other de-identified, anonymized data (including from other customers) based on Customer’s use of the Services and use such data for any of the following purposes: internal research and development; development of tools, methodologies, algorithms and processes; machine learning'
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: DocSend
provenance_date: '2026-11-09'
provider_name: DocSend
provider_slug: docsend
slug: docsend-ai-preferences
source_date: '2026-11-09'
source_filename: docsend-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.docsend.com/terms-of-service/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: DocSend\naid: docsend\nurl: https://www.docsend.com/terms-of-service/\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: conditional\n  text: 'DocSend may generate data that has been de-identified, anonymized and aggregated with other de-identified,\n    anonymized data (including from other customers) based on Customer’s use of the Services and use such data for\n    any of the following purposes: internal research and development; development of tools, methodologies, algorithms\n    and processes; machine learning'\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\n\
  agent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: Customer agrees not to access the Services by any means other than through the interface that is provided\n    by DocSend for accessing the Services\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://www.docsend.com\n"
source_yaml_url: https://artifacts.apis.io/docsend/ai-preferences/docsend-ai-preferences.yml
stated_fields:
- train_ai
- agent_actions
summary_line: 2 quoted statements, read from DocSend's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Enterprise
- Document Sharing
- Sales Enablement
- Analytics
- Virtual Data Room
- E-Signature
- MCP
- Dropbox
---
