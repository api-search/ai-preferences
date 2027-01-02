---
api_specs:
- filename: lazyweb-com-antigravity-md-api-openapi.yml
  format: yaml
  label: lazyweb-com Antigravity.md API
  slug: lazyweb-com-antigravity-md-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lazyweb-com/openapi/lazyweb-com-antigravity-md-api-openapi.yml
- filename: lazyweb-com-chatgpt-md-api-openapi.yml
  format: yaml
  label: lazyweb-com Chatgpt.md API
  slug: lazyweb-com-chatgpt-md-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lazyweb-com/openapi/lazyweb-com-chatgpt-md-api-openapi.yml
- filename: lazyweb-com-claude-md-api-openapi.yml
  format: yaml
  label: lazyweb-com Claude.md API
  slug: lazyweb-com-claude-md-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lazyweb-com/openapi/lazyweb-com-claude-md-api-openapi.yml
- filename: lazyweb-com-codex-md-api-openapi.yml
  format: yaml
  label: lazyweb-com Codex.md API
  slug: lazyweb-com-codex-md-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lazyweb-com/openapi/lazyweb-com-codex-md-api-openapi.yml
- filename: lazyweb-com-cursor-md-api-openapi.yml
  format: yaml
  label: lazyweb-com Cursor.md API
  slug: lazyweb-com-cursor-md-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lazyweb-com/openapi/lazyweb-com-cursor-md-api-openapi.yml
- filename: lazyweb-com-index-md-api-openapi.yml
  format: yaml
  label: lazyweb-com Index.md API
  slug: lazyweb-com-index-md-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lazyweb-com/openapi/lazyweb-com-index-md-api-openapi.yml
- filename: lazyweb-com-install-sh-api-openapi.yml
  format: yaml
  label: lazyweb-com Install.sh API
  slug: lazyweb-com-install-sh-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lazyweb-com/openapi/lazyweb-com-install-sh-api-openapi.yml
- filename: lazyweb-com-mcp-api-openapi.yml
  format: yaml
  label: lazyweb-com MCP API
  slug: lazyweb-com-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lazyweb-com/openapi/lazyweb-com-mcp-api-openapi.yml
- filename: lazyweb-com-pricing-md-api-openapi.yml
  format: yaml
  label: lazyweb-com Pricing.md API
  slug: lazyweb-com-pricing-md-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lazyweb-com/openapi/lazyweb-com-pricing-md-api-openapi.yml
- filename: lazyweb-com-use-lazyweb-md-api-openapi.yml
  format: yaml
  label: lazyweb-com Use Lazyweb.md API
  slug: lazyweb-com-use-lazyweb-md-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lazyweb-com/openapi/lazyweb-com-use-lazyweb-md-api-openapi.yml
- filename: lazyweb-com-well-known-api-openapi.yml
  format: yaml
  label: lazyweb-com .well Known API
  slug: lazyweb-com-well-known-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lazyweb-com/openapi/lazyweb-com-well-known-api-openapi.yml
- filename: lazyweb-com-public-api-openapi.yml
  format: yaml
  label: lazyweb-com Public API
  slug: lazyweb-com-public-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lazyweb-com/openapi/lazyweb-com-public-api-openapi.yml
claim_count: 3
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: bulk-scrape or systematically redistribute the research library outside your own product work
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: allowed
    text: Hosted tools answer from your published content using AI models.
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: https://www.lazyweb.com/llms.txt
    x-probed: https://lazyweb.com
  train_ai:
    stance: prohibited
    text: We don't sell Customer Data and don't use it to train AI models.
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: lazyweb-com
provenance_date: '2026-11-09'
provider_name: lazyweb-com
provider_slug: lazyweb-com
slug: lazyweb-com-ai-preferences
source_date: '2026-11-09'
source_filename: lazyweb-com-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.lazyweb.com/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: lazyweb-com\naid: lazyweb-com\nurl: https://www.lazyweb.com/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: We don't sell Customer Data and don't use it to train AI models.\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: allowed\n  text: Hosted tools answer from your published content using AI models.\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: bulk-scrape or systematically redistribute the research library outside your own product work\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header:\
  \ false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://www.lazyweb.com/llms.txt\n  x-probed: https://lazyweb.com\n"
source_yaml_url: https://artifacts.apis.io/lazyweb-com/ai-preferences/lazyweb-com-ai-preferences.yml
stated_fields:
- train_ai
- ai_use
- agent_actions
summary_line: 3 quoted statements, read from lazyweb-com's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Software-as-a-Service
- Growth
- Artificial Intelligence
- No-Code
---
