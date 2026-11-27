---
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: utilize any automated methods to bypass, access, use, or integrate with the Services or its contents, including other user account information
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: conditional
    text: the Services may incorporate the use of third-party artificial intelligence technologies or third-party Large Language Systems, including but not limited to the OpenAI API
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: null
    x-probed: https://www.salesape.ai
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
name: Salesape
provenance_date: '2026-11-10'
provider_name: Salesape
provider_slug: salesape
slug: salesape-ai-preferences
source_date: '2026-11-10'
source_filename: salesape-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.salesape.ai/terms-and-conditions
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Salesape\naid: salesape\nurl: https://www.salesape.ai/terms-and-conditions\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: conditional\n  text: the Services may incorporate the use of third-party artificial intelligence technologies or third-party\n    Large Language Systems, including but not limited to the OpenAI API\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: utilize any automated methods to bypass, access, use, or integrate with the Services or its contents,\
  \ including\n    other user account information\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://www.salesape.ai\n"
source_yaml_url: https://artifacts.apis.io/salesape/ai-preferences/salesape-ai-preferences.yml
stated_fields:
- ai_use
- agent_actions
summary_line: 2 quoted statements, read from Salesape's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Enterprise
- Artificial Intelligence
- Sales
- Lead Qualification
- AI Agents
- CRM
- Conversational AI
---
