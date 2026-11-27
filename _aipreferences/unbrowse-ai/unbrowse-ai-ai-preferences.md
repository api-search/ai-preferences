---
api_specs:
- filename: unbrowse-ai-account-api-openapi.yml
  format: yaml
  label: unbrowse-ai Account API
  slug: unbrowse-ai-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/unbrowse-ai/openapi/unbrowse-ai-account-api-openapi.yml
- filename: unbrowse-ai-apps-tools-api-openapi.yml
  format: yaml
  label: unbrowse-ai Apps & tools API
  slug: unbrowse-ai-apps-tools-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/unbrowse-ai/openapi/unbrowse-ai-apps-tools-api-openapi.yml
- filename: unbrowse-ai-capabilities-api-openapi.yml
  format: yaml
  label: unbrowse-ai Capabilities API
  slug: unbrowse-ai-capabilities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/unbrowse-ai/openapi/unbrowse-ai-capabilities-api-openapi.yml
- filename: unbrowse-ai-connected-apps-api-openapi.yml
  format: yaml
  label: unbrowse-ai Connected apps API
  slug: unbrowse-ai-connected-apps-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/unbrowse-ai/openapi/unbrowse-ai-connected-apps-api-openapi.yml
- filename: unbrowse-ai-indexing-api-openapi.yml
  format: yaml
  label: unbrowse-ai Indexing API
  slug: unbrowse-ai-indexing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/unbrowse-ai/openapi/unbrowse-ai-indexing-api-openapi.yml
- filename: unbrowse-ai-learning-api-openapi.yml
  format: yaml
  label: unbrowse-ai Learning API
  slug: unbrowse-ai-learning-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/unbrowse-ai/openapi/unbrowse-ai-learning-api-openapi.yml
- filename: unbrowse-ai-logins-vault-api-openapi.yml
  format: yaml
  label: unbrowse-ai Logins & vault API
  slug: unbrowse-ai-logins-vault-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/unbrowse-ai/openapi/unbrowse-ai-logins-vault-api-openapi.yml
- filename: unbrowse-ai-marketplace-api-openapi.yml
  format: yaml
  label: unbrowse-ai Marketplace API
  slug: unbrowse-ai-marketplace-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/unbrowse-ai/openapi/unbrowse-ai-marketplace-api-openapi.yml
- filename: unbrowse-ai-orgs-api-openapi.yml
  format: yaml
  label: unbrowse-ai Orgs API
  slug: unbrowse-ai-orgs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/unbrowse-ai/openapi/unbrowse-ai-orgs-api-openapi.yml
- filename: unbrowse-ai-pages-api-openapi.yml
  format: yaml
  label: unbrowse-ai Pages API
  slug: unbrowse-ai-pages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/unbrowse-ai/openapi/unbrowse-ai-pages-api-openapi.yml
- filename: unbrowse-ai-replays-api-openapi.yml
  format: yaml
  label: unbrowse-ai Replays API
  slug: unbrowse-ai-replays-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/unbrowse-ai/openapi/unbrowse-ai-replays-api-openapi.yml
- filename: unbrowse-ai-runs-api-openapi.yml
  format: yaml
  label: unbrowse-ai Runs API
  slug: unbrowse-ai-runs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/unbrowse-ai/openapi/unbrowse-ai-runs-api-openapi.yml
- filename: unbrowse-ai-saved-queries-api-openapi.yml
  format: yaml
  label: unbrowse-ai Saved queries API
  slug: unbrowse-ai-saved-queries-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/unbrowse-ai/openapi/unbrowse-ai-saved-queries-api-openapi.yml
- filename: unbrowse-ai-sites-api-openapi.yml
  format: yaml
  label: unbrowse-ai Sites API
  slug: unbrowse-ai-sites-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/unbrowse-ai/openapi/unbrowse-ai-sites-api-openapi.yml
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: conditional
    text: You are responsible for what you ask Unbrowse to do on other websites, and for complying with those websites’ terms and with the law.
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
    aipref_header: null
    content_signals: null
    llms_txt_url: https://unbrowse.ai/llms.txt
    x-probed: https://unbrowse.ai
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
name: unbrowse-ai
provenance_date: '2026-11-10'
provider_name: unbrowse-ai
provider_slug: unbrowse-ai
slug: unbrowse-ai-ai-preferences
source_date: '2026-11-10'
source_filename: unbrowse-ai-ai-preferences.yml
source_heading: AI Preferences
source_page: https://unbrowse.ai/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: unbrowse-ai\naid: unbrowse-ai\nurl: https://unbrowse.ai/terms\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: conditional\n  text: You are responsible for what you ask Unbrowse to do on other websites, and for complying with those websites’\n    terms and with the law.\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: null\n  content_signals: null\n  ai_txt_url: null\n  llms_txt_url: https://unbrowse.ai/llms.txt\n\
  \  x-probed: https://unbrowse.ai\n"
source_yaml_url: https://artifacts.apis.io/unbrowse-ai/ai-preferences/unbrowse-ai-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from unbrowse-ai's own page on 2026-11-10.
synthetic: false
tags:
- AI Agents
- Developer Tools
---
