---
api_specs:
- filename: bugmojo-com-openapi-generated.yml
  format: yaml
  label: BugMojo API
  slug: bugmojo-com-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bugmojo-com/openapi/_ae-authored/bugmojo-com-openapi-generated.yml
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: conditional
    text: An agent connected through OAuth acts with your own role in your workspaces.
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: conditional
    text: BugMojo lets you connect AI coding agents (for example via MCP) and assign issues to them. When you do, you direct us to share the relevant issue data with the agent or tool you connect
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: https://www.bugmojo.com/llms.txt
    x-probed: https://www.bugmojo.com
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
name: BugMojo
provenance_date: '2026-11-09'
provider_name: BugMojo
provider_slug: bugmojo-com
slug: bugmojo-com-ai-preferences
source_date: '2026-11-09'
source_filename: bugmojo-com-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.bugmojo.com/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: BugMojo\naid: bugmojo-com\nurl: https://www.bugmojo.com/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: conditional\n  text: BugMojo lets you connect AI coding agents (for example via MCP) and assign issues to them. When you do,\n    you direct us to share the relevant issue data with the agent or tool you connect\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: conditional\n  text: An agent connected through OAuth acts with your own role in your workspaces.\nagent_purchases:\n \
  \ stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://www.bugmojo.com/llms.txt\n  x-probed: https://www.bugmojo.com\n"
source_yaml_url: https://artifacts.apis.io/bugmojo-com/ai-preferences/bugmojo-com-ai-preferences.yml
stated_fields:
- ai_use
- agent_actions
summary_line: 2 quoted statements, read from BugMojo's own page on 2026-11-09.
synthetic: false
tags:
- Bug Tracking
- Artificial Intelligence
- Developer Tools
- Session Replay
- Open Source
---
