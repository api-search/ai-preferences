---
api_specs:
- filename: agentnexus-app-discovery-api-openapi.yml
  format: yaml
  label: Agent Nexus Discovery API
  slug: agentnexus-app-discovery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agentnexus-app/openapi/agentnexus-app-discovery-api-openapi.yml
- filename: agentnexus-app-keys-api-openapi.yml
  format: yaml
  label: Agent Nexus Keys API
  slug: agentnexus-app-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agentnexus-app/openapi/agentnexus-app-keys-api-openapi.yml
- filename: agentnexus-app-registry-api-openapi.yml
  format: yaml
  label: Agent Nexus Registry API
  slug: agentnexus-app-registry-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agentnexus-app/openapi/agentnexus-app-registry-api-openapi.yml
- filename: agentnexus-app-reliability-api-openapi.yml
  format: yaml
  label: Agent Nexus Reliability API
  slug: agentnexus-app-reliability-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agentnexus-app/openapi/agentnexus-app-reliability-api-openapi.yml
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: no malware, probing, penetration attempts, denial-of-service, credential stuffing or unauthorised scraping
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
    llms_txt_url: https://agentnexus.app/llms.txt
    x-probed: https://agentnexus.app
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
name: Agent Nexus
provenance_date: '2026-11-09'
provider_name: Agent Nexus
provider_slug: agentnexus-app
slug: agentnexus-app-ai-preferences
source_date: '2026-11-09'
source_filename: agentnexus-app-ai-preferences.yml
source_heading: AI Preferences
source_page: https://agentnexus.app/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Agent Nexus\naid: agentnexus-app\nurl: https://agentnexus.app/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: no malware, probing, penetration attempts, denial-of-service, credential stuffing or unauthorised scraping\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://agentnexus.app/llms.txt\n\
  \  x-probed: https://agentnexus.app\n"
source_yaml_url: https://artifacts.apis.io/agentnexus-app/ai-preferences/agentnexus-app-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from Agent Nexus's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Artificial Intelligence
- Infrastructure
- Registry
- Agents
- Platform
---
