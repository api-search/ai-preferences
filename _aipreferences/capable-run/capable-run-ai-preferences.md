---
api_specs:
- filename: capable-run-openapi-generated.yml
  format: yaml
  label: Capable API
  slug: capable-run-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/capable-run/openapi/_ae-authored/capable-run-openapi-generated.yml
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: conditional
    text: On an authorized request, Capable returns the requested, permitted Customer Data to the connected assistant and can perform permitted CRM actions.
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: conditional
    text: Data returned through MCP is disclosed to and processed by the connected assistant provider under the agreement, account type, and settings applicable to the Authorized User or their organisation.
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: https://capable.run/llms.txt
    x-probed: https://capable.run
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
name: Capable
provenance_date: '2026-11-09'
provider_name: Capable
provider_slug: capable-run
slug: capable-run-ai-preferences
source_date: '2026-11-09'
source_filename: capable-run-ai-preferences.yml
source_heading: AI Preferences
source_page: https://capable.run/legal/terms-of-service
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Capable\naid: capable-run\nurl: https://capable.run/legal/terms-of-service\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: conditional\n  text: Data returned through MCP is disclosed to and processed by the connected assistant provider under the agreement,\n    account type, and settings applicable to the Authorized User or their organisation.\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: conditional\n  text: On an authorized request, Capable returns the requested, permitted Customer\
  \ Data to the connected assistant\n    and can perform permitted CRM actions.\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://capable.run/llms.txt\n  x-probed: https://capable.run\n"
source_yaml_url: https://artifacts.apis.io/capable-run/ai-preferences/capable-run-ai-preferences.yml
stated_fields:
- ai_use
- agent_actions
summary_line: 2 quoted statements, read from Capable's own page on 2026-11-09.
synthetic: false
tags:
- CRM
- Artificial Intelligence
- MCP
- Software-as-a-Service
- Sales
---
