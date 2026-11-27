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
    text: We may disclose information we receive to vendors that provide artificial intelligence services that provide backend support for our Services.
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: https://www.numero.ai/llms.txt
    x-probed: https://numero.ai
  train_ai:
    stance: allowed
    text: To train, develop, and improve the artificial intelligence, machine learning, and models that we use to support our Services;
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Numero
provenance_date: '2026-11-10'
provider_name: Numero
provider_slug: numero
slug: numero-ai-preferences
source_date: '2026-11-10'
source_filename: numero-ai-preferences.yml
source_heading: AI Preferences
source_page: https://app.numero.ai/privacy
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Numero\naid: numero\nurl: https://app.numero.ai/privacy\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: allowed\n  text: To train, develop, and improve the artificial intelligence, machine learning, and models that we use to\n    support our Services;\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: allowed\n  text: We may disclose information we receive to vendors that provide artificial intelligence services that provide\n    backend support for our Services.\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: unstated\n  text: null\nagent_purchases:\n  stance:\
  \ unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://www.numero.ai/llms.txt\n  x-probed: https://numero.ai\n"
source_yaml_url: https://artifacts.apis.io/numero/ai-preferences/numero-ai-preferences.yml
stated_fields:
- train_ai
- ai_use
summary_line: 2 quoted statements, read from Numero's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Enterprise Saas
- Political Campaigns
- Fundraising
- Donor Management
- CRM
- Email
- Nonprofit Technology
---
