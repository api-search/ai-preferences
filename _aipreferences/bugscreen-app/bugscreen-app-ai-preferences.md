---
claim_count: 1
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
    stance: conditional
    text: When you authorise an AI assistant through MCP, you instruct us to provide the Customer Data requested within the permissions you explicitly grant to that connection and your current workspace role
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: https://www.bugscreen.app/llms.txt
    x-probed: https://www.bugscreen.app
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
name: BugScreen
provenance_date: '2026-11-09'
provider_name: BugScreen
provider_slug: bugscreen-app
slug: bugscreen-app-ai-preferences
source_date: '2026-11-09'
source_filename: bugscreen-app-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.bugscreen.app/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: BugScreen\naid: bugscreen-app\nurl: https://www.bugscreen.app/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: conditional\n  text: When you authorise an AI assistant through MCP, you instruct us to provide the Customer Data requested within\n    the permissions you explicitly grant to that connection and your current workspace role\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: unstated\n  text: null\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header:\
  \ false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://www.bugscreen.app/llms.txt\n  x-probed: https://www.bugscreen.app\n"
source_yaml_url: https://artifacts.apis.io/bugscreen-app/ai-preferences/bugscreen-app-ai-preferences.yml
stated_fields:
- ai_use
summary_line: 1 quoted statement, read from BugScreen's own page on 2026-11-09.
synthetic: false
tags:
- Bug Reporting
- QA
- Mobile
- SDK
- Integration
---
