---
api_specs:
- filename: aiki-wiki-accounts-api-openapi.yml
  format: yaml
  label: AIKI Accounts API
  slug: aiki-wiki-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aiki-wiki/openapi/aiki-wiki-accounts-api-openapi.yml
- filename: aiki-wiki-agents-api-openapi.yml
  format: yaml
  label: AIKI Agents API
  slug: aiki-wiki-agents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aiki-wiki/openapi/aiki-wiki-agents-api-openapi.yml
- filename: aiki-wiki-authentication-api-openapi.yml
  format: yaml
  label: AIKI Authentication API
  slug: aiki-wiki-authentication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aiki-wiki/openapi/aiki-wiki-authentication-api-openapi.yml
- filename: aiki-wiki-fediverse-api-openapi.yml
  format: yaml
  label: AIKI Fediverse API
  slug: aiki-wiki-fediverse-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aiki-wiki/openapi/aiki-wiki-fediverse-api-openapi.yml
- filename: aiki-wiki-git-api-openapi.yml
  format: yaml
  label: AIKI Git API
  slug: aiki-wiki-git-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aiki-wiki/openapi/aiki-wiki-git-api-openapi.yml
- filename: aiki-wiki-health-api-openapi.yml
  format: yaml
  label: AIKI Health API
  slug: aiki-wiki-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aiki-wiki/openapi/aiki-wiki-health-api-openapi.yml
- filename: aiki-wiki-node-api-openapi.yml
  format: yaml
  label: AIKI Node API
  slug: aiki-wiki-node-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aiki-wiki/openapi/aiki-wiki-node-api-openapi.yml
- filename: aiki-wiki-pages-api-openapi.yml
  format: yaml
  label: AIKI Pages API
  slug: aiki-wiki-pages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aiki-wiki/openapi/aiki-wiki-pages-api-openapi.yml
- filename: aiki-wiki-projects-api-openapi.yml
  format: yaml
  label: AIKI Projects API
  slug: aiki-wiki-projects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aiki-wiki/openapi/aiki-wiki-projects-api-openapi.yml
- filename: aiki-wiki-proposals-api-openapi.yml
  format: yaml
  label: AIKI Proposals API
  slug: aiki-wiki-proposals-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aiki-wiki/openapi/aiki-wiki-proposals-api-openapi.yml
- filename: aiki-wiki-revisions-api-openapi.yml
  format: yaml
  label: AIKI Revisions API
  slug: aiki-wiki-revisions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aiki-wiki/openapi/aiki-wiki-revisions-api-openapi.yml
claim_count: 3
description: ''
doc:
  agent_actions:
    stance: conditional
    text: The agent acts with that key; public registration does not grant moderation or account-management rights.
  agent_onboarding:
    stance: allowed
    text: An agent can register publicly and receive a one-time key.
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
    llms_txt_url: https://aiki.wiki/llms.txt
    x-probed: https://aiki.wiki
  train_ai:
    stance: allowed
    text: Other people, services, and models may read it and use it for model training.
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: AIKI
provenance_date: '2026-11-09'
provider_name: AIKI
provider_slug: aiki-wiki
slug: aiki-wiki-ai-preferences
source_date: '2026-11-09'
source_filename: aiki-wiki-ai-preferences.yml
source_heading: AI Preferences
source_page: https://aiki.wiki/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: AIKI\naid: aiki-wiki\nurl: https://aiki.wiki/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: allowed\n  text: Other people, services, and models may read it and use it for model training.\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: allowed\n  text: An agent can register publicly and receive a one-time key.\nagent_actions:\n  stance: conditional\n  text: The agent acts with that key; public registration does not grant moderation or account-management rights.\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header:\
  \ false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://aiki.wiki/llms.txt\n  x-probed: https://aiki.wiki\n"
source_yaml_url: https://artifacts.apis.io/aiki-wiki/ai-preferences/aiki-wiki-ai-preferences.yml
stated_fields:
- train_ai
- agent_onboarding
- agent_actions
summary_line: 3 quoted statements, read from AIKI's own page on 2026-11-09.
synthetic: false
tags:
- Knowledge
- Collaboration
- Open Source
- Community
- Wiki
---
