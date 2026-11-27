---
api_specs:
- filename: autoposting-ai-agents-api-openapi.yml
  format: yaml
  label: Autoposting.ai Agents API
  slug: autoposting-ai-agents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/autoposting-ai/openapi/autoposting-ai-agents-api-openapi.yml
- filename: autoposting-ai-api-keys-api-openapi.yml
  format: yaml
  label: Autoposting.ai API Keys API
  slug: autoposting-ai-api-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/autoposting-ai/openapi/autoposting-ai-api-keys-api-openapi.yml
- filename: autoposting-ai-auth-api-openapi.yml
  format: yaml
  label: Autoposting.ai Auth API
  slug: autoposting-ai-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/autoposting-ai/openapi/autoposting-ai-auth-api-openapi.yml
- filename: autoposting-ai-billing-api-openapi.yml
  format: yaml
  label: Autoposting.ai Billing API
  slug: autoposting-ai-billing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/autoposting-ai/openapi/autoposting-ai-billing-api-openapi.yml
- filename: autoposting-ai-brands-api-openapi.yml
  format: yaml
  label: Autoposting.ai Brands API
  slug: autoposting-ai-brands-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/autoposting-ai/openapi/autoposting-ai-brands-api-openapi.yml
- filename: autoposting-ai-carousels-api-openapi.yml
  format: yaml
  label: Autoposting.ai Carousels API
  slug: autoposting-ai-carousels-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/autoposting-ai/openapi/autoposting-ai-carousels-api-openapi.yml
- filename: autoposting-ai-clips-api-openapi.yml
  format: yaml
  label: Autoposting.ai Clips API
  slug: autoposting-ai-clips-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/autoposting-ai/openapi/autoposting-ai-clips-api-openapi.yml
- filename: autoposting-ai-knowledge-base-api-openapi.yml
  format: yaml
  label: Autoposting.ai Knowledge Base API
  slug: autoposting-ai-knowledge-base-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/autoposting-ai/openapi/autoposting-ai-knowledge-base-api-openapi.yml
- filename: autoposting-ai-notifications-api-openapi.yml
  format: yaml
  label: Autoposting.ai Notifications API
  slug: autoposting-ai-notifications-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/autoposting-ai/openapi/autoposting-ai-notifications-api-openapi.yml
- filename: autoposting-ai-organizations-api-openapi.yml
  format: yaml
  label: Autoposting.ai Organizations API
  slug: autoposting-ai-organizations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/autoposting-ai/openapi/autoposting-ai-organizations-api-openapi.yml
- filename: autoposting-ai-platform-oauth-api-openapi.yml
  format: yaml
  label: Autoposting.ai Platform OAuth API
  slug: autoposting-ai-platform-oauth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/autoposting-ai/openapi/autoposting-ai-platform-oauth-api-openapi.yml
- filename: autoposting-ai-posts-api-openapi.yml
  format: yaml
  label: Autoposting.ai Posts API
  slug: autoposting-ai-posts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/autoposting-ai/openapi/autoposting-ai-posts-api-openapi.yml
- filename: autoposting-ai-teams-api-openapi.yml
  format: yaml
  label: Autoposting.ai Teams API
  slug: autoposting-ai-teams-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/autoposting-ai/openapi/autoposting-ai-teams-api-openapi.yml
- filename: autoposting-ai-usage-api-openapi.yml
  format: yaml
  label: Autoposting.ai Usage API
  slug: autoposting-ai-usage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/autoposting-ai/openapi/autoposting-ai-usage-api-openapi.yml
- filename: autoposting-ai-webhooks-api-openapi.yml
  format: yaml
  label: Autoposting.ai Webhooks API
  slug: autoposting-ai-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/autoposting-ai/openapi/autoposting-ai-webhooks-api-openapi.yml
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: Use automated scripts or bots against the Service itself (distinct from publishing automation, which is the product's purpose)
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: conditional
    text: grant us a limited, non-exclusive license to process your content solely to provide the Service
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: https://autoposting.ai/llms.txt
    x-probed: https://autoposting.ai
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
name: Autoposting.ai
provenance_date: '2026-11-09'
provider_name: Autoposting.ai
provider_slug: autoposting-ai
slug: autoposting-ai-ai-preferences
source_date: '2026-11-09'
source_filename: autoposting-ai-ai-preferences.yml
source_heading: AI Preferences
source_page: https://autoposting.ai/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Autoposting.ai\naid: autoposting-ai\nurl: https://autoposting.ai/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: conditional\n  text: grant us a limited, non-exclusive license to process your content solely to provide the Service\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: Use automated scripts or bots against the Service itself (distinct from publishing automation, which is\n    the product's purpose)\nagent_purchases:\n  stance: unstated\n  text: null\n\
  signals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://autoposting.ai/llms.txt\n  x-probed: https://autoposting.ai\n"
source_yaml_url: https://artifacts.apis.io/autoposting-ai/ai-preferences/autoposting-ai-ai-preferences.yml
stated_fields:
- ai_use
- agent_actions
summary_line: 2 quoted statements, read from Autoposting.ai's own page on 2026-11-09.
synthetic: false
tags:
- Artificial Intelligence
- Social Media
- Automation
- Marketing
- Developer Tools
- Company
---
