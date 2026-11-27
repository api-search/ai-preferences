---
claim_count: 3
description: ''
doc:
  agent_actions:
    stance: conditional
    text: You must expressly authorize any Agent before it accesses, manages, or modifies your cloud environment
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: allowed
    text: Agents operate based on prompts, instructions, and configurations provided by you or your authorized users.
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: https://www.pointfive.co/llms.txt
    x-probed: https://www.pointfive.co
  train_ai:
    stance: allowed
    text: improve and develop the Services, including underlying AI models
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Pointfive
provenance_date: '2026-11-10'
provider_name: Pointfive
provider_slug: pointfive
slug: pointfive-ai-preferences
source_date: '2026-11-10'
source_filename: pointfive-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.pointfive.co/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Pointfive\naid: pointfive\nurl: https://www.pointfive.co/terms\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: allowed\n  text: improve and develop the Services, including underlying AI models\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: allowed\n  text: Agents operate based on prompts, instructions, and configurations provided by you or your authorized users.\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: conditional\n  text: You must expressly authorize any Agent before it accesses, manages, or modifies your cloud environment\nagent_purchases:\n  stance:\
  \ unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://www.pointfive.co/llms.txt\n  x-probed: https://www.pointfive.co\n"
source_yaml_url: https://artifacts.apis.io/pointfive/ai-preferences/pointfive-ai-preferences.yml
stated_fields:
- train_ai
- ai_use
- agent_actions
summary_line: 3 quoted statements, read from Pointfive's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Cloud Saas
- FinOps
- Cloud Cost Optimization
- Cloud Infrastructure
- Kubernetes
- AI Infrastructure
- MCP
---
