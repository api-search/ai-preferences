---
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: conditional
    text: We do not authorise automated access to this site, including collection for the purpose of building, training or fine tuning a machine learning model, without our written permission.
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
    aipref_header: null
    content_signals: null
    llms_txt_url: null
    x-probed: https://feesable.ai
  train_ai:
    stance: conditional
    text: We do not authorise automated access to this site, including collection for the purpose of building, training or fine tuning a machine learning model, without our written permission.
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Feesable
provenance_date: '2026-11-09'
provider_name: Feesable
provider_slug: feesable
slug: feesable-ai-preferences
source_date: '2026-11-09'
source_filename: feesable-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.feesable.ai/terms/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Feesable\naid: feesable\nurl: https://www.feesable.ai/terms/\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: conditional\n  text: We do not authorise automated access to this site, including collection for the purpose of building, training\n    or fine tuning a machine learning model, without our written permission.\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: conditional\n  text: We do not authorise automated access to this site, including collection for the purpose of building, training\n\
  \    or fine tuning a machine learning model, without our written permission.\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: null\n  content_signals: null\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://feesable.ai\n"
source_yaml_url: https://artifacts.apis.io/feesable/ai-preferences/feesable-ai-preferences.yml
stated_fields:
- train_ai
- agent_actions
summary_line: 2 quoted statements, read from Feesable's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Embedded Finance
- Fintech
- Lending
- Loan Origination
- Debt Capital Management
- Treasury Management
- Credit Decisioning
- KYC
- Payments Infrastructure
---
