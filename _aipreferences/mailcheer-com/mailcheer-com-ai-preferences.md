---
api_specs:
- filename: mailcheer-com-campaigns-api-openapi.yml
  format: yaml
  label: mailcheer-com Campaigns API
  slug: mailcheer-com-campaigns-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mailcheer-com/openapi/mailcheer-com-campaigns-api-openapi.yml
- filename: mailcheer-com-emails-api-openapi.yml
  format: yaml
  label: mailcheer-com Emails API
  slug: mailcheer-com-emails-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mailcheer-com/openapi/mailcheer-com-emails-api-openapi.yml
- filename: mailcheer-com-subscribers-api-openapi.yml
  format: yaml
  label: mailcheer-com Subscribers API
  slug: mailcheer-com-subscribers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mailcheer-com/openapi/mailcheer-com-subscribers-api-openapi.yml
- filename: mailcheer-com-suppression-api-openapi.yml
  format: yaml
  label: mailcheer-com Suppression API
  slug: mailcheer-com-suppression-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mailcheer-com/openapi/mailcheer-com-suppression-api-openapi.yml
- filename: mailcheer-com-webhooks-api-openapi.yml
  format: yaml
  label: mailcheer-com Webhooks API
  slug: mailcheer-com-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mailcheer-com/openapi/mailcheer-com-webhooks-api-openapi.yml
- filename: mailcheer-com-workspace-api-openapi.yml
  format: yaml
  label: mailcheer-com Workspace API
  slug: mailcheer-com-workspace-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mailcheer-com/openapi/mailcheer-com-workspace-api-openapi.yml
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: conditional
    text: An application you authorize to access your workspace acts on your behalf, with the permissions you grant it and under your responsibility; you can withdraw that access at any time.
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
    llms_txt_url: https://mailcheer.com/llms.txt
    x-probed: https://mailcheer.com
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
name: mailcheer-com
provenance_date: '2026-11-10'
provider_name: mailcheer-com
provider_slug: mailcheer-com
slug: mailcheer-com-ai-preferences
source_date: '2026-11-10'
source_filename: mailcheer-com-ai-preferences.yml
source_heading: AI Preferences
source_page: https://mailcheer.com/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: mailcheer-com\naid: mailcheer-com\nurl: https://mailcheer.com/terms\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: conditional\n  text: An application you authorize to access your workspace acts on your behalf, with the permissions you grant\n    it and under your responsibility; you can withdraw that access at any time.\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals:\
  \ false\n  ai_txt_url: null\n  llms_txt_url: https://mailcheer.com/llms.txt\n  x-probed: https://mailcheer.com\n"
source_yaml_url: https://artifacts.apis.io/mailcheer-com/ai-preferences/mailcheer-com-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from mailcheer-com's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Newsletters
- Marketing
- Artificial Intelligence
---
