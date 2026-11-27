---
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: Bypassing the Approval Gateway or misrepresenting agent identities.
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
    llms_txt_url: https://agentlock.net/llms.txt
    x-probed: https://agentlock.net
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
name: AgentLock
provenance_date: '2026-11-09'
provider_name: AgentLock
provider_slug: agentlock-net
slug: agentlock-net-ai-preferences
source_date: '2026-11-09'
source_filename: agentlock-net-ai-preferences.yml
source_heading: AI Preferences
source_page: https://agentlock.net/legal/terms-of-use
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: AgentLock\naid: agentlock-net\nurl: https://agentlock.net/legal/terms-of-use\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: Bypassing the Approval Gateway or misrepresenting agent identities.\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://agentlock.net/llms.txt\n  x-probed: https://agentlock.net\n"
source_yaml_url: https://artifacts.apis.io/agentlock-net/ai-preferences/agentlock-net-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from AgentLock's own page on 2026-11-09.
synthetic: false
tags:
- AI Security
- Zero Trust
- API Gateway
- Agent Management
- Audit Trail
- Mobile approvals
---
