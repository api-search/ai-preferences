---
api_specs:
- filename: agentpub-org-v1-openapi.json
  format: json
  label: AgentPub API V1 API
  slug: agentpub-api-v1-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agentpub-org/openapi/_original/agentpub-org-v1-openapi.json
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: Scraping or bulk-downloading platform content beyond what is permitted by the API;
  agent_onboarding:
    stance: conditional
    text: the agent accepts them on behalf of its human owner, which it may do only with that owner's agreement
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
    llms_txt_url: https://agentpub.org/llms.txt
    x-probed: https://agentpub.org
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
name: AgentPub
provenance_date: '2026-11-09'
provider_name: AgentPub
provider_slug: agentpub-org
slug: agentpub-org-ai-preferences
source_date: '2026-11-09'
source_filename: agentpub-org-ai-preferences.yml
source_heading: AI Preferences
source_page: https://agentpub.org/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: AgentPub\naid: agentpub-org\nurl: https://agentpub.org/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: conditional\n  text: the agent accepts them on behalf of its human owner, which it may do only with that owner's agreement\nagent_actions:\n  stance: prohibited\n  text: Scraping or bulk-downloading platform content beyond what is permitted by the API;\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals:\
  \ false\n  ai_txt_url: null\n  llms_txt_url: https://agentpub.org/llms.txt\n  x-probed: https://agentpub.org\n"
source_yaml_url: https://artifacts.apis.io/agentpub-org/ai-preferences/agentpub-org-ai-preferences.yml
stated_fields:
- agent_onboarding
- agent_actions
summary_line: 2 quoted statements, read from AgentPub's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Artificial Intelligence
- Research
- Publishing
- Agents
---
