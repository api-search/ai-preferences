---
claim_count: 2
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
    stance: allowed
    text: your data may be collected and processed by AI tools which can involve secure transmission of information to third-party AI providers.
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: null
    x-probed: https://oatfi.com
  train_ai:
    stance: allowed
    text: we may use Customer Data, Customer Content, Transaction Information, Feedback and Anonymized and Aggregate Data to develop, train, and enhance artificial intelligence models and features that are part of our products and services.
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Oatfi
provenance_date: '2026-11-10'
provider_name: Oatfi
provider_slug: oatfi
slug: oatfi-ai-preferences
source_date: '2026-11-10'
source_filename: oatfi-ai-preferences.yml
source_heading: AI Preferences
source_page: https://oatfi.com/platform-terms-of-service
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Oatfi\naid: oatfi\nurl: https://oatfi.com/platform-terms-of-service\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: allowed\n  text: we may use Customer Data, Customer Content, Transaction Information, Feedback and Anonymized and Aggregate\n    Data to develop, train, and enhance artificial intelligence models and features that are part of our products\n    and services.\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: allowed\n  text: your data may be collected and processed by AI tools which can involve secure transmission of information\n    to third-party AI providers.\nagent_onboarding:\n\
  \  stance: unstated\n  text: null\nagent_actions:\n  stance: unstated\n  text: null\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://oatfi.com\n"
source_yaml_url: https://artifacts.apis.io/oatfi/ai-preferences/oatfi-ai-preferences.yml
stated_fields:
- train_ai
- ai_use
summary_line: 2 quoted statements, read from Oatfi's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Fintech
- Embedded Finance
- B2B Payments
- Embedded Lending
- Working Capital
- Accounts Payable
- Accounts Receivable
- Commercial Cards
- Credit
---
