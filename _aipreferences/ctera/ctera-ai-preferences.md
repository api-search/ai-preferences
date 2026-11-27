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
    stance: conditional
    text: where the Software enables Customer to connect to, access, use, or interact with any third-party AI service, large language model, agent, model provider, or similar third-party service selected by Customer or its end users, Customer is solely responsible for selecting, contracting with, and paying for such third-party service
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: https://www.ctera.com/llms.txt
    x-probed: https://www.ctera.com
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
name: CTERA
provenance_date: '2026-11-09'
provider_name: CTERA
provider_slug: ctera
slug: ctera-ai-preferences
source_date: '2026-11-09'
source_filename: ctera-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.ctera.com/eula/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: CTERA\naid: ctera\nurl: https://www.ctera.com/eula/\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\n  truncated: true\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: conditional\n  text: where the Software enables Customer to connect to, access, use, or interact with any third-party AI service,\n    large language model, agent, model provider, or similar third-party service selected by Customer or its end\n    users, Customer is solely responsible for selecting, contracting with, and paying for such third-party service\nagent_onboarding:\n  stance: unstated\n  text:\
  \ null\nagent_actions:\n  stance: unstated\n  text: null\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://www.ctera.com/llms.txt\n  x-probed: https://www.ctera.com\n"
source_yaml_url: https://artifacts.apis.io/ctera/ai-preferences/ctera-ai-preferences.yml
stated_fields:
- ai_use
summary_line: 1 quoted statement, read from CTERA's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Cloud
- Storage
- File Storage
- Global File System
- Data Management
- Edge Computing
- Cyber Protection
- Hybrid Cloud
- Unstructured Data
---
