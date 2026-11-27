---
api_specs:
- filename: corenexis-com-openapi-generated.yml
  format: yaml
  label: corenexis-com API
  slug: corenexis-com-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/corenexis-com/openapi/_ae-authored/corenexis-com-openapi-generated.yml
claim_count: 4
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: Systematically retrieve data or content from the Services to create or compile a collection, compilation, database, or directory without written permission from us
  agent_onboarding:
    stance: prohibited
    text: Do not use automated means to create accounts or applications
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: conditional
    text: You may connect Cashly to AI assistants (for example ChatGPT) and other apps through the Cashly MCP server, API keys or OAuth.
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: null
    x-probed: https://corenexis.com
  train_ai:
    stance: conditional
    text: Use our Services to build or train a directly competing product
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: corenexis-com
provenance_date: '2026-11-09'
provider_name: corenexis-com
provider_slug: corenexis-com
slug: corenexis-com-ai-preferences
source_date: '2026-11-09'
source_filename: corenexis-com-ai-preferences.yml
source_heading: AI Preferences
source_page: https://corenexis.com/terms-of-service
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: corenexis-com\naid: corenexis-com\nurl: https://corenexis.com/terms-of-service\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\n  truncated: true\ntrain_ai:\n  stance: conditional\n  text: Use our Services to build or train a directly competing product\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: conditional\n  text: You may connect Cashly to AI assistants (for example ChatGPT) and other apps through the Cashly MCP server,\n    API keys or OAuth.\nagent_onboarding:\n  stance: prohibited\n  text: Do not use automated means to create accounts or applications\nagent_actions:\n  stance: prohibited\n  text: Systematically\
  \ retrieve data or content from the Services to create or compile a collection, compilation,\n    database, or directory without written permission from us\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://corenexis.com\n"
source_yaml_url: https://artifacts.apis.io/corenexis-com/ai-preferences/corenexis-com-ai-preferences.yml
stated_fields:
- train_ai
- ai_use
- agent_onboarding
- agent_actions
summary_line: 4 quoted statements, read from corenexis-com's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Platform
- Developer Tools
- Fintech
- Software-as-a-Service
---
