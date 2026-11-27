---
api_specs:
- filename: invokely-openapi-generated.yml
  format: yaml
  label: Invokely API
  slug: invokely-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/invokely/openapi/_ae-authored/invokely-openapi-generated.yml
- filename: invokely-rank-api-openapi.yml
  format: yaml
  label: Invokely Rank API
  slug: invokely-rank-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/invokely/openapi/invokely-rank-api-openapi.yml
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: allowed
    text: You can let an AI agent or MCP client, such as Claude, ChatGPT or Cursor, use Invokely on your behalf by giving it an API key or approving it through OAuth.
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: allowed
    text: You may use the figures you receive in your own products, agents, analyses and publications, including commercial ones, as long as you respect the source licenses and these terms.
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: https://invokely.ai/llms.txt
    x-probed: https://invokely.ai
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
name: Invokely
provenance_date: '2026-11-09'
provider_name: Invokely
provider_slug: invokely
slug: invokely-ai-preferences
source_date: '2026-11-09'
source_filename: invokely-ai-preferences.yml
source_heading: AI Preferences
source_page: https://invokely.ai/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Invokely\naid: invokely\nurl: https://invokely.ai/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: allowed\n  text: You may use the figures you receive in your own products, agents, analyses and publications, including commercial\n    ones, as long as you respect the source licenses and these terms.\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: allowed\n  text: You can let an AI agent or MCP client, such as Claude, ChatGPT or Cursor, use Invokely on your behalf by\n    giving it\
  \ an API key or approving it through OAuth.\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://invokely.ai/llms.txt\n  x-probed: https://invokely.ai\n"
source_yaml_url: https://artifacts.apis.io/invokely/ai-preferences/invokely-ai-preferences.yml
stated_fields:
- ai_use
- agent_actions
summary_line: 2 quoted statements, read from Invokely's own page on 2026-11-09.
synthetic: false
tags:
- Statistics
- Economic Data
- Public Data
- Data API
---
