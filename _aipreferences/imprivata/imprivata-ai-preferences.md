---
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: (f) access any Cloud Service in order to build a competitive product or service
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
    llms_txt_url: https://www.imprivata.com/llms.txt
    x-probed: https://www.imprivata.com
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
name: Imprivata
provenance_date: '2026-11-09'
provider_name: Imprivata
provider_slug: imprivata
slug: imprivata-ai-preferences
source_date: '2026-11-09'
source_filename: imprivata-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.imprivata.com/legal/imprivata-master-cloud-services-agreement
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Imprivata\naid: imprivata\nurl: https://www.imprivata.com/legal/imprivata-master-cloud-services-agreement\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: (f) access any Cloud Service in order to build a competitive product or service\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://www.imprivata.com/llms.txt\n\
  \  x-probed: https://www.imprivata.com\n"
source_yaml_url: https://artifacts.apis.io/imprivata/ai-preferences/imprivata-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from Imprivata's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Identity
- Identity and Access Management
- Authentication
- SSO
- Privileged Access Management
- Healthcare
- Security
- Passwordless
---
