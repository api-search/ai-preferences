---
api_specs:
- filename: alice-api-keys-api-openapi.yml
  format: yaml
  label: Alice api keys API
  slug: alice-api-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/alice/openapi/alice-api-keys-api-openapi.yml
- filename: alice-collection-api-openapi.yml
  format: yaml
  label: Alice Collection API
  slug: alice-collection-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/alice/openapi/alice-collection-api-openapi.yml
- filename: alice-content-api-openapi.yml
  format: yaml
  label: Alice Content API
  slug: alice-content-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/alice/openapi/alice-content-api-openapi.yml
- filename: alice-flags-api-openapi.yml
  format: yaml
  label: Alice Flags API
  slug: alice-flags-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/alice/openapi/alice-flags-api-openapi.yml
- filename: alice-users-api-openapi.yml
  format: yaml
  label: Alice Users API
  slug: alice-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/alice/openapi/alice-users-api-openapi.yml
- filename: alice-wonderbuild-api-openapi.yml
  format: yaml
  label: Alice WonderBuild API
  slug: alice-wonderbuild-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/alice/openapi/alice-wonderbuild-api-openapi.yml
- filename: alice-wonderfence-api-openapi.yml
  format: yaml
  label: Alice WonderFence API
  slug: alice-wonderfence-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/alice/openapi/alice-wonderfence-api-openapi.yml
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: use or launch any automated system (including without limitation, “robots” and “spiders”) to access the Site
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
name: Alice
provenance_date: '2026-11-09'
provider_name: Alice
provider_slug: alice
slug: alice-ai-preferences
source_date: '2026-11-09'
source_filename: alice-ai-preferences.yml
source_heading: AI Preferences
source_page: https://alice.io/terms-of-use
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Alice\naid: alice\nurl: https://alice.io/terms-of-use\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: use or launch any automated system (including without limitation, “robots” and “spiders”) to access the\n    Site\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://alice.io/llms.txt\n  x-probed:\
  \ https://alice.io\n"
source_yaml_url: https://artifacts.apis.io/alice/ai-preferences/alice-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from Alice's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Developer Tools
- AI Security
- AI Safety
- Content Moderation
- Trust and Safety
- LLM Guardrails
- Red Teaming
- Generative AI
---
