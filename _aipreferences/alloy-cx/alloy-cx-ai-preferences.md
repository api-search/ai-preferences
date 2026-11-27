---
api_specs:
- filename: alloy-cx-openapi-generated.yml
  format: yaml
  label: Alloy API
  slug: alloy-cx-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/alloy-cx/openapi/_ae-authored/alloy-cx-openapi-generated.yml
claim_count: 4
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: Except as may be the result of standard search engine or Internet browser usage, use, launch, develop, or distribute any automated system, including without limitation, any spider, robot, cheat utility, scraper, or offline reader that accesses the Services
  agent_onboarding:
    stance: prohibited
    text: creating user accounts by automated means or under false pretenses
  agent_purchases:
    stance: prohibited
    text: Use a buying agent or purchasing agent to make purchases on the Services.
  ai_use:
    stance: conditional
    text: Prompt content submitted to an AI teammate is transferred according to the customer's own provider configuration, using the API key or authorised connection the customer supplies.
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: https://alloy.cx/llms.txt
    x-probed: https://alloy.cx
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
name: Alloy
provenance_date: '2026-11-09'
provider_name: Alloy
provider_slug: alloy-cx
slug: alloy-cx-ai-preferences
source_date: '2026-11-09'
source_filename: alloy-cx-ai-preferences.yml
source_heading: AI Preferences
source_page: https://alloy.cx/terms-of-service
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Alloy\naid: alloy-cx\nurl: https://alloy.cx/terms-of-service\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: conditional\n  text: Prompt content submitted to an AI teammate is transferred according to the customer's own provider configuration,\n    using the API key or authorised connection the customer supplies.\nagent_onboarding:\n  stance: prohibited\n  text: creating user accounts by automated means or under false pretenses\nagent_actions:\n  stance: prohibited\n  text: Except as may be the result of standard search\
  \ engine or Internet browser usage, use, launch, develop, or\n    distribute any automated system, including without limitation, any spider, robot, cheat utility, scraper, or\n    offline reader that accesses the Services\nagent_purchases:\n  stance: prohibited\n  text: Use a buying agent or purchasing agent to make purchases on the Services.\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://alloy.cx/llms.txt\n  x-probed: https://alloy.cx\n"
source_yaml_url: https://artifacts.apis.io/alloy-cx/ai-preferences/alloy-cx-ai-preferences.yml
stated_fields:
- ai_use
- agent_onboarding
- agent_actions
- agent_purchases
summary_line: 4 quoted statements, read from Alloy's own page on 2026-11-09.
synthetic: false
tags:
- Real Estate
- Artificial Intelligence
- Investment
- Automation
- CRM
---
