---
api_specs:
- filename: developerhub-documentation-api-openapi.yml
  format: yaml
  label: DeveloperHub Documentation API
  slug: developerhub-documentation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/developerhub/openapi/developerhub-documentation-api-openapi.yml
- filename: developerhub-project-api-openapi.yml
  format: yaml
  label: DeveloperHub Project API
  slug: developerhub-project-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/developerhub/openapi/developerhub-project-api-openapi.yml
- filename: developerhub-reader-access-api-openapi.yml
  format: yaml
  label: DeveloperHub Reader Access API
  slug: developerhub-reader-access-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/developerhub/openapi/developerhub-reader-access-api-openapi.yml
- filename: developerhub-changelog-api-openapi.yml
  format: yaml
  label: DeveloperHub Changelog API
  slug: developerhub-changelog-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/developerhub/openapi/developerhub-changelog-api-openapi.yml
- filename: developerhub-page-api-openapi.yml
  format: yaml
  label: DeveloperHub Page API
  slug: developerhub-page-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/developerhub/openapi/developerhub-page-api-openapi.yml
- filename: developerhub-reference-api-openapi.yml
  format: yaml
  label: DeveloperHub Reference API
  slug: developerhub-reference-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/developerhub/openapi/developerhub-reference-api-openapi.yml
- filename: developerhub-version-api-openapi.yml
  format: yaml
  label: DeveloperHub Version API
  slug: developerhub-version-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/developerhub/openapi/developerhub-version-api-openapi.yml
claim_count: 2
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
    stance: allowed
    text: To provide the AI Features, we send the content they need to third party AI providers.
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: https://developerhub.io/llms.txt
    x-probed: https://developerhub.io
  train_ai:
    stance: prohibited
    text: We send AI requests only to providers who do not retain your content or use it to train their models.
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: DeveloperHub
provenance_date: '2026-11-09'
provider_name: DeveloperHub
provider_slug: developerhub
slug: developerhub-ai-preferences
source_date: '2026-11-09'
source_filename: developerhub-ai-preferences.yml
source_heading: AI Preferences
source_page: https://developerhub.io/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: DeveloperHub\naid: developerhub\nurl: https://developerhub.io/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: We send AI requests only to providers who do not retain your content or use it to train their models.\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: allowed\n  text: To provide the AI Features, we send the content they need to third party AI providers.\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: unstated\n  text: null\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals:\
  \ false\n  ai_txt_url: null\n  llms_txt_url: https://developerhub.io/llms.txt\n  x-probed: https://developerhub.io\n"
source_yaml_url: https://artifacts.apis.io/developerhub/ai-preferences/developerhub-ai-preferences.yml
stated_fields:
- train_ai
- ai_use
summary_line: 2 quoted statements, read from DeveloperHub's own page on 2026-11-09.
synthetic: false
tags:
- API Reference
- Developer Portal
- Documentation
- Knowledge Base
- OpenAPI
- Docs as Code
- MCP
- Agent Skills
---
