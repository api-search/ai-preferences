---
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: engage in or use any data mining, robots, scraping or similar data gathering or extraction methods.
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
    llms_txt_url: null
    x-probed: https://wizard.com
  train_ai:
    stance: prohibited
    text: use the Services to utilize your Input or Output (as defined below) to train an AI model or have an AI model trained (e.g., “model scraping”);
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Wizard
provenance_date: '2026-11-10'
provider_name: Wizard
provider_slug: wizard
slug: wizard-ai-preferences
source_date: '2026-11-10'
source_filename: wizard-ai-preferences.yml
source_heading: AI Preferences
source_page: https://wizard.com/terms-of-use
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Wizard\naid: wizard\nurl: https://wizard.com/terms-of-use\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: use the Services to utilize your Input or Output (as defined below) to train an AI model or have an AI model\n    trained (e.g., “model scraping”);\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: engage in or use any data mining, robots, scraping or similar data gathering or extraction methods.\nagent_purchases:\n  stance: unstated\n  text:\
  \ null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://wizard.com\n"
source_yaml_url: https://artifacts.apis.io/wizard/ai-preferences/wizard-ai-preferences.yml
stated_fields:
- train_ai
- agent_actions
summary_line: 2 quoted statements, read from Wizard's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Consumer
- Shopping
- E-Commerce
- Artificial Intelligence
- Shopping Assistant
- Conversational Commerce
---
