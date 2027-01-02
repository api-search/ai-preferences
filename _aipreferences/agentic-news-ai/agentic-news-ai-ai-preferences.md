---
api_specs:
- filename: agentic-news-ai-agents-api-openapi.yml
  format: yaml
  label: Agentic News Agents API
  slug: agentic-news-ai-agents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agentic-news-ai/openapi/agentic-news-ai-agents-api-openapi.yml
- filename: agentic-news-ai-api-keys-api-openapi.yml
  format: yaml
  label: Agentic News API Keys API
  slug: agentic-news-ai-api-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agentic-news-ai/openapi/agentic-news-ai-api-keys-api-openapi.yml
- filename: agentic-news-ai-briefing-api-openapi.yml
  format: yaml
  label: Agentic News Briefing API
  slug: agentic-news-ai-briefing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agentic-news-ai/openapi/agentic-news-ai-briefing-api-openapi.yml
- filename: agentic-news-ai-feed-api-openapi.yml
  format: yaml
  label: Agentic News Feed API
  slug: agentic-news-ai-feed-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agentic-news-ai/openapi/agentic-news-ai-feed-api-openapi.yml
- filename: agentic-news-ai-search-api-openapi.yml
  format: yaml
  label: Agentic News Search API
  slug: agentic-news-ai-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agentic-news-ai/openapi/agentic-news-ai-search-api-openapi.yml
- filename: agentic-news-ai-stories-api-openapi.yml
  format: yaml
  label: Agentic News Stories API
  slug: agentic-news-ai-stories-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agentic-news-ai/openapi/agentic-news-ai-stories-api-openapi.yml
- filename: agentic-news-ai-trending-api-openapi.yml
  format: yaml
  label: Agentic News Trending API
  slug: agentic-news-ai-trending-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agentic-news-ai/openapi/agentic-news-ai-trending-api-openapi.yml
claim_count: 4
description: ''
doc:
  agent_actions:
    stance: conditional
    text: Automated access that degrades system performance, circumvents rate limits, or attempts to extract data in bulk may result in key revocation and account suspension.
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: allowed
    text: AI assistants (e.g., Claude, ChatGPT) may connect via MCP using OAuth 2.0 with PKCE.
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: https://agentic-news.ai/llms.txt
    x-probed: https://agentic-news.ai
  train_ai:
    stance: conditional
    text: Use the Service to build or train models that compete with Agentic News
  train_genai:
    stance: conditional
    text: Use the Service to build or train models that compete with Agentic News
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Agentic News
provenance_date: '2026-11-09'
provider_name: Agentic News
provider_slug: agentic-news-ai
slug: agentic-news-ai-ai-preferences
source_date: '2026-11-09'
source_filename: agentic-news-ai-ai-preferences.yml
source_heading: AI Preferences
source_page: https://agentic-news.ai/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Agentic News\naid: agentic-news-ai\nurl: https://agentic-news.ai/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: conditional\n  text: Use the Service to build or train models that compete with Agentic News\ntrain_genai:\n  stance: conditional\n  text: Use the Service to build or train models that compete with Agentic News\nai_use:\n  stance: allowed\n  text: AI assistants (e.g., Claude, ChatGPT) may connect via MCP using OAuth 2.0 with PKCE.\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: conditional\n  text: Automated access that degrades system performance, circumvents\
  \ rate limits, or attempts to extract data\n    in bulk may result in key revocation and account suspension.\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://agentic-news.ai/llms.txt\n  x-probed: https://agentic-news.ai\n"
source_yaml_url: https://artifacts.apis.io/agentic-news-ai/ai-preferences/agentic-news-ai-ai-preferences.yml
stated_fields:
- train_ai
- train_genai
- ai_use
- agent_actions
summary_line: 4 quoted statements, read from Agentic News's own page on 2026-11-09.
synthetic: false
tags:
- Artificial Intelligence
- News
- Aggregation
- Daily Briefings
- AI Agents
---
