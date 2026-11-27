---
api_specs:
- filename: scrunch-ai-agent-traffic-api-openapi.yml
  format: yaml
  label: Scrunch AI Agent Traffic API
  slug: scrunch-ai-agent-traffic-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scrunch-ai/openapi/scrunch-ai-agent-traffic-api-openapi.yml
- filename: scrunch-ai-ai-referrals-api-openapi.yml
  format: yaml
  label: Scrunch AI AI Referrals API
  slug: scrunch-ai-ai-referrals-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scrunch-ai/openapi/scrunch-ai-ai-referrals-api-openapi.yml
- filename: scrunch-ai-axp-render-api-openapi.yml
  format: yaml
  label: Scrunch AI Axp Render API
  slug: scrunch-ai-axp-render-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scrunch-ai/openapi/scrunch-ai-axp-render-api-openapi.yml
- filename: scrunch-ai-brands-api-openapi.yml
  format: yaml
  label: Scrunch AI Brands API
  slug: scrunch-ai-brands-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scrunch-ai/openapi/scrunch-ai-brands-api-openapi.yml
- filename: scrunch-ai-orchestration-api-openapi.yml
  format: yaml
  label: Scrunch AI Orchestration API
  slug: scrunch-ai-orchestration-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scrunch-ai/openapi/scrunch-ai-orchestration-api-openapi.yml
- filename: scrunch-ai-page-audits-api-openapi.yml
  format: yaml
  label: Scrunch AI Page Audits API
  slug: scrunch-ai-page-audits-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scrunch-ai/openapi/scrunch-ai-page-audits-api-openapi.yml
- filename: scrunch-ai-prompts-api-openapi.yml
  format: yaml
  label: Scrunch AI Prompts API
  slug: scrunch-ai-prompts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scrunch-ai/openapi/scrunch-ai-prompts-api-openapi.yml
- filename: scrunch-ai-query-api-openapi.yml
  format: yaml
  label: Scrunch AI Query API
  slug: scrunch-ai-query-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scrunch-ai/openapi/scrunch-ai-query-api-openapi.yml
- filename: scrunch-ai-responses-api-openapi.yml
  format: yaml
  label: Scrunch AI Responses API
  slug: scrunch-ai-responses-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scrunch-ai/openapi/scrunch-ai-responses-api-openapi.yml
- filename: scrunch-ai-sitemap-api-openapi.yml
  format: yaml
  label: Scrunch AI Sitemap API
  slug: scrunch-ai-sitemap-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scrunch-ai/openapi/scrunch-ai-sitemap-api-openapi.yml
- filename: scrunch-ai-signals-api-openapi.yml
  format: yaml
  label: Scrunch AI Signals API
  slug: scrunch-ai-signals-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scrunch-ai/openapi/scrunch-ai-signals-api-openapi.yml
- filename: scrunch-ai-collections-api-openapi.yml
  format: yaml
  label: Scrunch AI Collections API
  slug: scrunch-ai-collections-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scrunch-ai/openapi/scrunch-ai-collections-api-openapi.yml
- filename: scrunch-ai-scrunch-data-api-api-openapi.yml
  format: yaml
  label: Scrunch AI Scrunch Data API
  slug: scrunch-ai-scrunch-data-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scrunch-ai/openapi/scrunch-ai-scrunch-data-api-api-openapi.yml
claim_count: 3
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: Engage in any data mining, or use “bots” or similar data gathering and extraction tools or methods in connection with this Site or the Services;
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
    llms_txt_url: https://scrunch.com/llms.txt
    x-probed: https://scrunch.com
  train_ai:
    stance: conditional
    text: If you do not want us to use your Content to train our models, you can opt out by emailing a request to
  train_genai:
    stance: prohibited
    text: use the Services to train or fine-tune any general-purpose (foundational) generative AI model;
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Scrunch AI
provenance_date: '2026-11-10'
provider_name: Scrunch AI
provider_slug: scrunch-ai
slug: scrunch-ai-ai-preferences
source_date: '2026-11-10'
source_filename: scrunch-ai-ai-preferences.yml
source_heading: AI Preferences
source_page: https://scrunch.com/terms/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Scrunch AI\naid: scrunch-ai\nurl: https://scrunch.com/terms/\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: conditional\n  text: If you do not want us to use your Content to train our models, you can opt out by emailing a request to\ntrain_genai:\n  stance: prohibited\n  text: use the Services to train or fine-tune any general-purpose (foundational) generative AI model;\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: Engage in any data mining, or use “bots” or similar data gathering and extraction tools or methods\
  \ in connection\n    with this Site or the Services;\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://scrunch.com/llms.txt\n  x-probed: https://scrunch.com\n"
source_yaml_url: https://artifacts.apis.io/scrunch-ai/ai-preferences/scrunch-ai-ai-preferences.yml
stated_fields:
- train_ai
- train_genai
- agent_actions
summary_line: 3 quoted statements, read from Scrunch AI's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Artificial Intelligence
- AI Search
- Answer Engine Optimization
- Generative Engine Optimization
- Brand Visibility
- Analytics
- SEO
- Agent Experience
- MCP
---
