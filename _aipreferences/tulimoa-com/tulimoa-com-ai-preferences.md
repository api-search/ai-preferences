---
api_specs:
- filename: tulimoa-com-openapi-generated.yml
  format: yaml
  label: tulimoa-com API
  slug: tulimoa-com-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tulimoa-com/openapi/_ae-authored/tulimoa-com-openapi-generated.yml
claim_count: 3
description: ''
doc:
  agent_actions:
    stance: conditional
    text: lets any agent read the public directory without authentication; submitting or editing your own listings through it requires signing in with your Tulimoa account.
  agent_onboarding:
    stance: prohibited
    text: registering accounts by automated means, scraping our database without written consent, and sharing your account sign-in credentials with third parties are prohibited and result in immediate suspension.
  agent_purchases:
    stance: allowed
    text: or when an agent registers a memory with a USDC payment through the x402 payment protocol.
  ai_use:
    stance: unstated
    text: null
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: https://tulimoa.com/llms.txt
    x-probed: https://tulimoa.com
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
name: tulimoa-com
provenance_date: '2026-11-10'
provider_name: tulimoa-com
provider_slug: tulimoa-com
slug: tulimoa-com-ai-preferences
source_date: '2026-11-10'
source_filename: tulimoa-com-ai-preferences.yml
source_heading: AI Preferences
source_page: https://tulimoa.com/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: tulimoa-com\naid: tulimoa-com\nurl: https://tulimoa.com/terms\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: prohibited\n  text: registering accounts by automated means, scraping our database without written consent, and sharing your\n    account sign-in credentials with third parties are prohibited and result in immediate suspension.\nagent_actions:\n  stance: conditional\n  text: lets any agent read the public directory without authentication; submitting or editing\
  \ your own listings\n    through it requires signing in with your Tulimoa account.\nagent_purchases:\n  stance: allowed\n  text: or when an agent registers a memory with a USDC payment through the x402 payment protocol.\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://tulimoa.com/llms.txt\n  x-probed: https://tulimoa.com\n"
source_yaml_url: https://artifacts.apis.io/tulimoa-com/ai-preferences/tulimoa-com-ai-preferences.yml
stated_fields:
- agent_onboarding
- agent_actions
- agent_purchases
summary_line: 3 quoted statements, read from tulimoa-com's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Directory
- Artificial Intelligence
- MCP
- Reviews
---
