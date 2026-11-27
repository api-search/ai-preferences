---
api_specs:
- filename: dokki-one-account-api-openapi.yml
  format: yaml
  label: Dokki Account API
  slug: dokki-one-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dokki-one/openapi/dokki-one-account-api-openapi.yml
- filename: dokki-one-agents-api-openapi.yml
  format: yaml
  label: Dokki Agents API
  slug: dokki-one-agents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dokki-one/openapi/dokki-one-agents-api-openapi.yml
- filename: dokki-one-collaboration-api-openapi.yml
  format: yaml
  label: Dokki Collaboration API
  slug: dokki-one-collaboration-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dokki-one/openapi/dokki-one-collaboration-api-openapi.yml
- filename: dokki-one-core-api-openapi.yml
  format: yaml
  label: Dokki Core API
  slug: dokki-one-core-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dokki-one/openapi/dokki-one-core-api-openapi.yml
- filename: dokki-one-organizations-api-openapi.yml
  format: yaml
  label: Dokki Organizations API
  slug: dokki-one-organizations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dokki-one/openapi/dokki-one-organizations-api-openapi.yml
- filename: dokki-one-publishing-api-openapi.yml
  format: yaml
  label: Dokki Publishing API
  slug: dokki-one-publishing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dokki-one/openapi/dokki-one-publishing-api-openapi.yml
- filename: dokki-one-resources-api-openapi.yml
  format: yaml
  label: Dokki Resources API
  slug: dokki-one-resources-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dokki-one/openapi/dokki-one-resources-api-openapi.yml
- filename: dokki-one-search-api-openapi.yml
  format: yaml
  label: Dokki Search API
  slug: dokki-one-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dokki-one/openapi/dokki-one-search-api-openapi.yml
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: conditional
    text: These clients can access or modify your Dokki workspaces according to the permissions and scopes you grant.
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
    llms_txt_url: https://dokki.one/llms.txt
    x-probed: https://dokki.one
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
name: Dokki
provenance_date: '2026-11-09'
provider_name: Dokki
provider_slug: dokki-one
slug: dokki-one-ai-preferences
source_date: '2026-11-09'
source_filename: dokki-one-ai-preferences.yml
source_heading: AI Preferences
source_page: https://dokki.one/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Dokki\naid: dokki-one\nurl: https://dokki.one/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: conditional\n  text: These clients can access or modify your Dokki workspaces according to the permissions and scopes you grant.\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://dokki.one/llms.txt\n  x-probed:\
  \ https://dokki.one\n"
source_yaml_url: https://artifacts.apis.io/dokki-one/ai-preferences/dokki-one-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from Dokki's own page on 2026-11-09.
synthetic: false
tags:
- Collaboration
- Knowledge Management
- Documents
- Agents
- MCP
- Artificial Intelligence
- Productivity
- Workspace
- Publishing
- Search
- Singapore
---
