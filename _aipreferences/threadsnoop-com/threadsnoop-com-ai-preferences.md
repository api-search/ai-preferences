---
api_specs:
- filename: threadsnoop-com-account-api-openapi.yml
  format: yaml
  label: threadsnoop-com Account API
  slug: threadsnoop-com-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/threadsnoop-com/openapi/threadsnoop-com-account-api-openapi.yml
- filename: threadsnoop-com-comments-api-openapi.yml
  format: yaml
  label: threadsnoop-com Comments API
  slug: threadsnoop-com-comments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/threadsnoop-com/openapi/threadsnoop-com-comments-api-openapi.yml
- filename: threadsnoop-com-posts-api-openapi.yml
  format: yaml
  label: threadsnoop-com Posts API
  slug: threadsnoop-com-posts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/threadsnoop-com/openapi/threadsnoop-com-posts-api-openapi.yml
- filename: threadsnoop-com-subreddits-api-openapi.yml
  format: yaml
  label: threadsnoop-com Subreddits API
  slug: threadsnoop-com-subreddits-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/threadsnoop-com/openapi/threadsnoop-com-subreddits-api-openapi.yml
- filename: threadsnoop-com-users-api-openapi.yml
  format: yaml
  label: threadsnoop-com Users API
  slug: threadsnoop-com-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/threadsnoop-com/openapi/threadsnoop-com-users-api-openapi.yml
claim_count: 1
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
    text: Using retrieved content as an input to your own product, research, or AI agent's output is fine
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: https://threadsnoop.com/llms.txt
    x-probed: https://threadsnoop.com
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
name: threadsnoop-com
provenance_date: '2026-11-10'
provider_name: threadsnoop-com
provider_slug: threadsnoop-com
slug: threadsnoop-com-ai-preferences
source_date: '2026-11-10'
source_filename: threadsnoop-com-ai-preferences.yml
source_heading: AI Preferences
source_page: https://threadsnoop.com/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: threadsnoop-com\naid: threadsnoop-com\nurl: https://threadsnoop.com/terms\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: allowed\n  text: Using retrieved content as an input to your own product, research, or AI agent's output is fine\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: unstated\n  text: null\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://threadsnoop.com/llms.txt\n\
  \  x-probed: https://threadsnoop.com\n"
source_yaml_url: https://artifacts.apis.io/threadsnoop-com/ai-preferences/threadsnoop-com-ai-preferences.yml
stated_fields:
- ai_use
summary_line: 1 quoted statement, read from threadsnoop-com's own page on 2026-11-10.
synthetic: false
tags:
- Reddit
- Artificial Intelligence
- MCP
- Read Only
---
