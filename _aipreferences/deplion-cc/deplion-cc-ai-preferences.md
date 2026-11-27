---
claim_count: 3
description: ''
doc:
  agent_actions:
    stance: conditional
    text: any action taken by an AI assistant, agent, script or third-party MCP client you have authorised — is deemed to be your action and binds you under these Terms
  agent_onboarding:
    source: https://deplion.cc/legal/acceptable-use-policy
    stance: prohibited
    text: create accounts by automated means
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: allowed
    text: automated analysis of page content and screenshots by third-party AI models
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: null
    x-probed: https://deplion.cc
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
name: Deplion
provenance_date: '2026-11-09'
provider_name: Deplion
provider_slug: deplion-cc
slug: deplion-cc-ai-preferences
source_date: '2026-11-09'
source_filename: deplion-cc-ai-preferences.yml
source_heading: AI Preferences
source_page: https://deplion.cc/legal/terms-of-service
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Deplion\naid: deplion-cc\nurl: https://deplion.cc/legal/terms-of-service\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\n  sources:\n  - https://deplion.cc/legal/acceptable-use-policy\n  - https://deplion.cc/legal/terms-of-service\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: allowed\n  text: automated analysis of page content and screenshots by third-party AI models\nagent_onboarding:\n  stance: prohibited\n  text: create accounts by automated means\n  source: https://deplion.cc/legal/acceptable-use-policy\nagent_actions:\n  stance: conditional\n  text: any action\
  \ taken by an AI assistant, agent, script or third-party MCP client you have authorised — is deemed\n    to be your action and binds you under these Terms\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://deplion.cc\n"
source_yaml_url: https://artifacts.apis.io/deplion-cc/ai-preferences/deplion-cc-ai-preferences.yml
stated_fields:
- ai_use
- agent_onboarding
- agent_actions
summary_line: 3 quoted statements, read from Deplion's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Artificial Intelligence
- MCP
- Website Publishing
- Web Hosting
- Deployment
- No-Code
- AI Agents
---
