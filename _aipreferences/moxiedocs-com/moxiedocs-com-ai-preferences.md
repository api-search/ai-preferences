---
api_specs:
- filename: moxiedocs-com-check-drift-api-openapi.yml
  format: yaml
  label: moxiedocs-com Check Drift API
  slug: moxiedocs-com-check-drift-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/moxiedocs-com/openapi/moxiedocs-com-check-drift-api-openapi.yml
- filename: moxiedocs-com-docs-api-openapi.yml
  format: yaml
  label: moxiedocs-com Docs API
  slug: moxiedocs-com-docs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/moxiedocs-com/openapi/moxiedocs-com-docs-api-openapi.yml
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
    text: Moxie Docs uses third-party AI providers to index repositories and generate documentation, recaps, MCP context, and PR content for your workspace.
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: true
    llms_txt_url: https://moxiedocs.com/llms.txt
    x-probed: https://moxiedocs.com
  train_ai:
    stance: prohibited
    text: We do not use your private repository content to train third-party or foundation models, and we do not sell customer data.
  train_genai:
    stance: prohibited
    text: We do not use your private repository content to train third-party or foundation models, and we do not sell customer data.
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: moxiedocs-com
provenance_date: '2026-11-10'
provider_name: moxiedocs-com
provider_slug: moxiedocs-com
slug: moxiedocs-com-ai-preferences
source_date: '2026-11-10'
source_filename: moxiedocs-com-ai-preferences.yml
source_heading: AI Preferences
source_page: https://moxiedocs.com/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: moxiedocs-com\naid: moxiedocs-com\nurl: https://moxiedocs.com/terms\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: We do not use your private repository content to train third-party or foundation models, and we do not sell\n    customer data.\ntrain_genai:\n  stance: prohibited\n  text: We do not use your private repository content to train third-party or foundation models, and we do not sell\n    customer data.\nai_use:\n  stance: allowed\n  text: Moxie Docs uses third-party AI providers to index repositories and generate documentation, recaps, MCP context,\n    and PR content for your\
  \ workspace.\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: unstated\n  text: null\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: true\n  ai_txt_url: null\n  llms_txt_url: https://moxiedocs.com/llms.txt\n  x-probed: https://moxiedocs.com\n"
source_yaml_url: https://artifacts.apis.io/moxiedocs-com/ai-preferences/moxiedocs-com-ai-preferences.yml
stated_fields:
- train_ai
- train_genai
- ai_use
summary_line: 3 quoted statements, read from moxiedocs-com's own page on 2026-11-10.
synthetic: false
tags:
- Documentation
- Artificial Intelligence
- GitHub
- Automation
- Developer Tools
---
