---
api_specs:
- filename: activefence-api-keys-api-openapi.yml
  format: yaml
  label: ActiveFence api keys API
  slug: activefence-api-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/activefence/openapi/activefence-api-keys-api-openapi.yml
- filename: activefence-collection-api-openapi.yml
  format: yaml
  label: ActiveFence Collection API
  slug: activefence-collection-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/activefence/openapi/activefence-collection-api-openapi.yml
- filename: activefence-content-api-openapi.yml
  format: yaml
  label: ActiveFence Content API
  slug: activefence-content-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/activefence/openapi/activefence-content-api-openapi.yml
- filename: activefence-flags-api-openapi.yml
  format: yaml
  label: ActiveFence Flags API
  slug: activefence-flags-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/activefence/openapi/activefence-flags-api-openapi.yml
- filename: activefence-users-api-openapi.yml
  format: yaml
  label: ActiveFence Users API
  slug: activefence-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/activefence/openapi/activefence-users-api-openapi.yml
- filename: activefence-wonderbuild-api-openapi.yml
  format: yaml
  label: ActiveFence Wonder Build API
  slug: activefence-wonderbuild-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/activefence/openapi/activefence-wonderbuild-api-openapi.yml
- filename: activefence-wonderfence-api-openapi.yml
  format: yaml
  label: ActiveFence Wonder Fence API
  slug: activefence-wonderfence-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/activefence/openapi/activefence-wonderfence-api-openapi.yml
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
    llms_txt_url: https://alice.io/llms.txt
    x-probed: https://alice.io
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
name: ActiveFence
provenance_date: '2026-11-09'
provider_name: ActiveFence
provider_slug: activefence
slug: activefence-ai-preferences
source_date: '2026-11-09'
source_filename: activefence-ai-preferences.yml
source_heading: AI Preferences
source_page: https://alice.io/terms-of-use
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: ActiveFence\naid: activefence\nurl: https://alice.io/terms-of-use\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: (iv) use or launch any automated system (including without limitation, “robots” and “spiders”) to access\n    the Site\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://alice.io/llms.txt\n\
  \  x-probed: https://alice.io\n"
source_yaml_url: https://artifacts.apis.io/activefence/ai-preferences/activefence-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from ActiveFence's own page on 2026-11-09.
synthetic: false
tags:
- AI Safety
- AI Security
- Trust and Safety
- Content Moderation
- Guardrails
- Red Teaming
- LLM Security
- Prompt Injection
- AI Governance
- Risk Scoring
- User Generated Content
- Child Safety
---
