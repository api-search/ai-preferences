---
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: (iv) use or launch any automated system (including without limitation, “robots” and “spiders”) to access the Site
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
    x-probed: https://heeler.com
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
name: Heeler
provenance_date: '2026-11-09'
provider_name: Heeler
provider_slug: heeler
slug: heeler-ai-preferences
source_date: '2026-11-09'
source_filename: heeler-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.heeler.com/terms-and-conditions
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Heeler\naid: heeler\nurl: https://www.heeler.com/terms-and-conditions\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: (iv) use or launch any automated system (including without limitation, “robots” and “spiders”) to access\n    the Site\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed:\
  \ https://heeler.com\n"
source_yaml_url: https://artifacts.apis.io/heeler/ai-preferences/heeler-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from Heeler's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Security
- Application Security
- DevSecOps
- Artificial Intelligence
- Agents
- MCP
- Agent Skills
- Code Security
- Vulnerability Management
- SAST
- Software Composition Analysis
- Secrets Detection
- AI SDLC
---
