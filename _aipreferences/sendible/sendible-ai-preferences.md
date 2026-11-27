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
    text: If you choose to use or enable Sendible AI, your Customer Property that is uploaded in Sendible (“Input”) will be used by Sendible AI and you will receive output generated and returned by Sendible AI based on your Input
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: null
    x-probed: https://www.sendible.com
  train_ai:
    stance: prohibited
    text: Your Customer Property won’t be used to train publicly available AI models.
  train_genai:
    stance: prohibited
    text: Our contracts with Third Party Service Providers of large language models and generative AI services do not give them permission to train their models on your Customer Property.
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Sendible
provenance_date: '2026-11-10'
provider_name: Sendible
provider_slug: sendible
slug: sendible-ai-preferences
source_date: '2026-11-10'
source_filename: sendible-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.sendible.com/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Sendible\naid: sendible\nurl: https://www.sendible.com/terms\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: Your Customer Property won’t be used to train publicly available AI models.\ntrain_genai:\n  stance: prohibited\n  text: Our contracts with Third Party Service Providers of large language models and generative AI services do\n    not give them permission to train their models on your Customer Property.\nai_use:\n  stance: allowed\n  text: If you choose to use or enable Sendible AI, your Customer Property that is uploaded in Sendible (“Input”)\n    will be used by Sendible AI and\
  \ you will receive output generated and returned by Sendible AI based on your\n    Input\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: unstated\n  text: null\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://www.sendible.com\n"
source_yaml_url: https://artifacts.apis.io/sendible/ai-preferences/sendible-ai-preferences.yml
stated_fields:
- train_ai
- train_genai
- ai_use
summary_line: 3 quoted statements, read from Sendible's own page on 2026-11-10.
synthetic: false
tags:
- Social Media
- Social Media Management
- Agencies
- Scheduling
- Analytics
- Monitoring
---
