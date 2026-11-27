---
api_specs:
- filename: versyka-com-openapi-generated.yml
  format: yaml
  label: versyka-com API
  slug: versyka-com-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/versyka-com/openapi/_ae-authored/versyka-com-openapi-generated.yml
claim_count: 5
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: you will not access the Services through automated or non-human means, whether through a bot, script or otherwise;
  agent_onboarding:
    stance: prohibited
    text: creating user accounts by automated means or under false pretenses.
  agent_purchases:
    stance: prohibited
    text: Use a buying agent or purchasing agent to make purchases on the Services.
  ai_use:
    stance: conditional
    text: For code migrations, the affected code is sent to Anthropic's Claude API to prepare the changes; version-bump pull requests do not use AI.
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: https://www.versyka.com/llms.txt
    x-probed: https://versyka.com
  train_ai:
    stance: prohibited
    text: Customer code is never used to train artificial intelligence or machine learning models.
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: versyka-com
provenance_date: '2026-11-10'
provider_name: versyka-com
provider_slug: versyka-com
slug: versyka-com-ai-preferences
source_date: '2026-11-10'
source_filename: versyka-com-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.versyka.com/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: versyka-com\naid: versyka-com\nurl: https://www.versyka.com/terms\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: Customer code is never used to train artificial intelligence or machine learning models.\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: conditional\n  text: For code migrations, the affected code is sent to Anthropic's Claude API to prepare the changes; version-bump\n    pull requests do not use AI.\nagent_onboarding:\n  stance: prohibited\n  text: creating user accounts by automated means or under false pretenses.\nagent_actions:\n  stance: prohibited\n\
  \  text: you will not access the Services through automated or non-human means, whether through a bot, script or\n    otherwise;\nagent_purchases:\n  stance: prohibited\n  text: Use a buying agent or purchasing agent to make purchases on the Services.\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://www.versyka.com/llms.txt\n  x-probed: https://versyka.com\n"
source_yaml_url: https://artifacts.apis.io/versyka-com/ai-preferences/versyka-com-ai-preferences.yml
stated_fields:
- train_ai
- ai_use
- agent_onboarding
- agent_actions
- agent_purchases
summary_line: 5 quoted statements, read from versyka-com's own page on 2026-11-10.
synthetic: false
tags:
- API Monitoring
- Developer Tools
- Automation
- Change Management
- Open Source
---
