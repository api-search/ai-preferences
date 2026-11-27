---
api_specs:
- filename: shipstar-ai-authentication-api-openapi.yml
  format: yaml
  label: shipstar-ai Authentication API
  slug: shipstar-ai-authentication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shipstar-ai/openapi/shipstar-ai-authentication-api-openapi.yml
- filename: shipstar-ai-banner-api-openapi.yml
  format: yaml
  label: shipstar-ai Banner API
  slug: shipstar-ai-banner-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shipstar-ai/openapi/shipstar-ai-banner-api-openapi.yml
- filename: shipstar-ai-blog-api-openapi.yml
  format: yaml
  label: shipstar-ai Blog API
  slug: shipstar-ai-blog-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shipstar-ai/openapi/shipstar-ai-blog-api-openapi.yml
- filename: shipstar-ai-changelog-api-openapi.yml
  format: yaml
  label: shipstar-ai Changelog API
  slug: shipstar-ai-changelog-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shipstar-ai/openapi/shipstar-ai-changelog-api-openapi.yml
- filename: shipstar-ai-changelog-subscriptions-api-openapi.yml
  format: yaml
  label: shipstar-ai Changelog Subscriptions API
  slug: shipstar-ai-changelog-subscriptions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shipstar-ai/openapi/shipstar-ai-changelog-subscriptions-api-openapi.yml
- filename: shipstar-ai-health-api-openapi.yml
  format: yaml
  label: shipstar-ai Health API
  slug: shipstar-ai-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shipstar-ai/openapi/shipstar-ai-health-api-openapi.yml
- filename: shipstar-ai-kb-api-openapi.yml
  format: yaml
  label: shipstar-ai Kb API
  slug: shipstar-ai-kb-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shipstar-ai/openapi/shipstar-ai-kb-api-openapi.yml
- filename: shipstar-ai-mailing-lists-api-openapi.yml
  format: yaml
  label: shipstar-ai Mailing Lists API
  slug: shipstar-ai-mailing-lists-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shipstar-ai/openapi/shipstar-ai-mailing-lists-api-openapi.yml
- filename: shipstar-ai-team-invitations-api-openapi.yml
  format: yaml
  label: shipstar-ai Team Invitations API
  slug: shipstar-ai-team-invitations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shipstar-ai/openapi/shipstar-ai-team-invitations-api-openapi.yml
claim_count: 3
description: ''
doc:
  agent_actions:
    stance: conditional
    text: Actions taken through the Service by an AI agent or app you have authorized count as your actions.
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: allowed
    text: The Service uses AI models to generate content.
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: https://shipstar.ai/llms.txt
    x-probed: https://shipstar.ai
  train_ai:
    stance: prohibited
    text: We do not use Customer Content to train AI models.
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: shipstar-ai
provenance_date: '2026-11-10'
provider_name: shipstar-ai
provider_slug: shipstar-ai
slug: shipstar-ai-ai-preferences
source_date: '2026-11-10'
source_filename: shipstar-ai-ai-preferences.yml
source_heading: AI Preferences
source_page: https://shipstar.ai/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: shipstar-ai\naid: shipstar-ai\nurl: https://shipstar.ai/terms\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: We do not use Customer Content to train AI models.\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: allowed\n  text: The Service uses AI models to generate content.\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: conditional\n  text: Actions taken through the Service by an AI agent or app you have authorized count as your actions.\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals:\
  \ false\n  ai_txt_url: null\n  llms_txt_url: https://shipstar.ai/llms.txt\n  x-probed: https://shipstar.ai\n"
source_yaml_url: https://artifacts.apis.io/shipstar-ai/ai-preferences/shipstar-ai-ai-preferences.yml
stated_fields:
- train_ai
- ai_use
- agent_actions
summary_line: 3 quoted statements, read from shipstar-ai's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Marketing
- Developer Tools
- Automation
- Open Source
---
