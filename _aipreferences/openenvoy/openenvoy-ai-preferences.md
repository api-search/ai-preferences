---
api_specs:
- filename: openenvoy-job-api-openapi.yml
  format: yaml
  label: OpenEnvoy Job API
  slug: openenvoy-job-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/openenvoy/openapi/openenvoy-job-api-openapi.yml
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
    llms_txt_url: https://www.openenvoy.com/llms.txt
    x-probed: https://www.openenvoy.com
  train_ai:
    stance: conditional
    text: Customer agrees that OpenEnvoy is hereby granted the right to use anonymized Customer Data to train its algorithms internally through machine learning techniques for such purpose.
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: OpenEnvoy
provenance_date: '2026-11-10'
provider_name: OpenEnvoy
provider_slug: openenvoy
slug: openenvoy-ai-preferences
source_date: '2026-11-10'
source_filename: openenvoy-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.openenvoy.com/services-agreement
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: OpenEnvoy\naid: openenvoy\nurl: https://www.openenvoy.com/services-agreement\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: conditional\n  text: Customer agrees that OpenEnvoy is hereby granted the right to use anonymized Customer Data to train its\n    algorithms internally through machine learning techniques for such purpose.\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: unstated\n  text: null\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n\
  \  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://www.openenvoy.com/llms.txt\n  x-probed: https://www.openenvoy.com\n"
source_yaml_url: https://artifacts.apis.io/openenvoy/ai-preferences/openenvoy-ai-preferences.yml
stated_fields:
- train_ai
summary_line: 1 quoted statement, read from OpenEnvoy's own page on 2026-11-10.
synthetic: false
tags:
- Accounts Payable
- Accounts Receivable
- Invoice Processing
- Finance Automation
- Accounting
- Procure-to-Pay
- Document Processing
- Artificial Intelligence
- ERP Integration
- Spend Management
- Procurement
---
