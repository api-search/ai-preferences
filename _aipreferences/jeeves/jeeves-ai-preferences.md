---
claim_count: 3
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
    text: Customer support — through AI-assisted or AI-generated responses to support inquiries
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: https://www.tryjeeves.com/llms.txt
    x-probed: https://www.tryjeeves.com
  train_ai:
    stance: conditional
    text: Jeeves uses account, transaction, and application data to develop, train, test, and improve the models that support the services described in Section 5.1
  train_genai:
    stance: conditional
    text: Jeeves does not use customer prompts, uploaded documents, or AI Agent Services Customer Data or Interaction Data to train or fine-tune general-purpose or generative AI models in identifiable form.
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Jeeves
provenance_date: '2026-11-09'
provider_name: Jeeves
provider_slug: jeeves
slug: jeeves-ai-preferences
source_date: '2026-11-09'
source_filename: jeeves-ai-preferences.yml
source_heading: AI Preferences
source_page: https://legal.tryjeeves.com/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Jeeves\naid: jeeves\nurl: https://legal.tryjeeves.com/\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\n  truncated: true\ntrain_ai:\n  stance: conditional\n  text: Jeeves uses account, transaction, and application data to develop, train, test, and improve the models that\n    support the services described in Section 5.1\ntrain_genai:\n  stance: conditional\n  text: Jeeves does not use customer prompts, uploaded documents, or AI Agent Services Customer Data or Interaction\n    Data to train or fine-tune general-purpose or generative AI models in identifiable form.\nai_use:\n  stance: allowed\n  text: Customer support — through\
  \ AI-assisted or AI-generated responses to support inquiries\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: unstated\n  text: null\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://www.tryjeeves.com/llms.txt\n  x-probed: https://www.tryjeeves.com\n"
source_yaml_url: https://artifacts.apis.io/jeeves/ai-preferences/jeeves-ai-preferences.yml
stated_fields:
- train_ai
- train_genai
- ai_use
summary_line: 3 quoted statements, read from Jeeves's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Fintech
- Corporate Cards
- Expense Management
- Cross-Border Payments
- Spend Management
- Global Payments
- Stablecoins
- Financial Services
- Corporate Credit
---
