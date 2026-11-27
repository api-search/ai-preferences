---
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: (c) using any automated system, including “robots,” “spiders,” “offline readers,” etc., to access the Services in a manner that sends more request messages to the servers hosting the Services than a human can reasonably produce in the same period of time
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
    llms_txt_url: https://accrual.com/llms.txt
    x-probed: https://www.accrual.com
  train_ai:
    stance: prohibited
    text: Accrual will not use Customer Content to train Accrual’s machine learning or artificial intelligence models.
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Accrual
provenance_date: '2026-11-09'
provider_name: Accrual
provider_slug: accrual
slug: accrual-ai-preferences
source_date: '2026-11-09'
source_filename: accrual-ai-preferences.yml
source_heading: AI Preferences
source_page: https://auth.accrual.com/legal/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Accrual\naid: accrual\nurl: https://auth.accrual.com/legal/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: Accrual will not use Customer Content to train Accrual’s machine learning or artificial intelligence models.\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: (c) using any automated system, including “robots,” “spiders,” “offline readers,” etc., to access the Services\n    in a manner that sends more request messages to the servers hosting\
  \ the Services than a human can reasonably\n    produce in the same period of time\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://accrual.com/llms.txt\n  x-probed: https://www.accrual.com\n"
source_yaml_url: https://artifacts.apis.io/accrual/ai-preferences/accrual-ai-preferences.yml
stated_fields:
- train_ai
- agent_actions
summary_line: 2 quoted statements, read from Accrual's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Fintech
- Accounting
- Tax
- Assurance
- Accounting Software
- Artificial Intelligence
- Software-as-a-Service
---
