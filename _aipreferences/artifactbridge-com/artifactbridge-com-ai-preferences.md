---
claim_count: 3
description: ''
doc:
  agent_actions:
    stance: conditional
    text: A change that an agent proposes to published or managed content takes effect only after a person with the right permission accepts it.
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: allowed
    text: grant AI agents scoped access to your documents through an OAuth-secured MCP server
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: true
    llms_txt_url: https://www.artifactbridge.com/llms.txt
    x-probed: https://www.artifactbridge.com
  train_ai:
    stance: prohibited
    text: We do not use your Content to train a general-purpose AI model.
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: ArtifactBridge
provenance_date: '2026-11-09'
provider_name: ArtifactBridge
provider_slug: artifactbridge-com
slug: artifactbridge-com-ai-preferences
source_date: '2026-11-09'
source_filename: artifactbridge-com-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.artifactbridge.com/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: ArtifactBridge\naid: artifactbridge-com\nurl: https://www.artifactbridge.com/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: We do not use your Content to train a general-purpose AI model.\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: allowed\n  text: grant AI agents scoped access to your documents through an OAuth-secured MCP server\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: conditional\n  text: A change that an agent proposes to published or managed content takes effect only after a person with the\n    right permission\
  \ accepts it.\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: true\n  ai_txt_url: null\n  llms_txt_url: https://www.artifactbridge.com/llms.txt\n  x-probed: https://www.artifactbridge.com\n"
source_yaml_url: https://artifacts.apis.io/artifactbridge-com/ai-preferences/artifactbridge-com-ai-preferences.yml
stated_fields:
- train_ai
- ai_use
- agent_actions
summary_line: 3 quoted statements, read from ArtifactBridge's own page on 2026-11-09.
synthetic: false
tags:
- Artificial Intelligence
- Collaboration
- Document Management
- Governance
- Agents
---
