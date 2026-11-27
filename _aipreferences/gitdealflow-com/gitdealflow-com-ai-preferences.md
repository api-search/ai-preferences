---
api_specs:
- filename: gitdealflow-com-agents-api-openapi.yml
  format: yaml
  label: GitDealFlow Agents API
  slug: gitdealflow-com-agents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gitdealflow-com/openapi/gitdealflow-com-agents-api-openapi.yml
- filename: gitdealflow-com-answer-api-openapi.yml
  format: yaml
  label: GitDealFlow Answer API
  slug: gitdealflow-com-answer-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gitdealflow-com/openapi/gitdealflow-com-answer-api-openapi.yml
- filename: gitdealflow-com-badges-api-openapi.yml
  format: yaml
  label: GitDealFlow Badges API
  slug: gitdealflow-com-badges-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gitdealflow-com/openapi/gitdealflow-com-badges-api-openapi.yml
- filename: gitdealflow-com-brand-api-openapi.yml
  format: yaml
  label: GitDealFlow Brand API
  slug: gitdealflow-com-brand-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gitdealflow-com/openapi/gitdealflow-com-brand-api-openapi.yml
- filename: gitdealflow-com-business-model-api-openapi.yml
  format: yaml
  label: GitDealFlow Business Model API
  slug: gitdealflow-com-business-model-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gitdealflow-com/openapi/gitdealflow-com-business-model-api-openapi.yml
- filename: gitdealflow-com-citation-api-openapi.yml
  format: yaml
  label: GitDealFlow Citation API
  slug: gitdealflow-com-citation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gitdealflow-com/openapi/gitdealflow-com-citation-api-openapi.yml
- filename: gitdealflow-com-community-api-openapi.yml
  format: yaml
  label: GitDealFlow Community API
  slug: gitdealflow-com-community-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gitdealflow-com/openapi/gitdealflow-com-community-api-openapi.yml
- filename: gitdealflow-com-deep-signal-api-openapi.yml
  format: yaml
  label: GitDealFlow Deep Signal API
  slug: gitdealflow-com-deep-signal-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gitdealflow-com/openapi/gitdealflow-com-deep-signal-api-openapi.yml
- filename: gitdealflow-com-glossary-api-openapi.yml
  format: yaml
  label: GitDealFlow Glossary API
  slug: gitdealflow-com-glossary-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gitdealflow-com/openapi/gitdealflow-com-glossary-api-openapi.yml
- filename: gitdealflow-com-markets-api-openapi.yml
  format: yaml
  label: GitDealFlow Markets API
  slug: gitdealflow-com-markets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gitdealflow-com/openapi/gitdealflow-com-markets-api-openapi.yml
- filename: gitdealflow-com-meta-api-openapi.yml
  format: yaml
  label: GitDealFlow Meta API
  slug: gitdealflow-com-meta-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gitdealflow-com/openapi/gitdealflow-com-meta-api-openapi.yml
- filename: gitdealflow-com-methodology-api-openapi.yml
  format: yaml
  label: GitDealFlow Methodology API
  slug: gitdealflow-com-methodology-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gitdealflow-com/openapi/gitdealflow-com-methodology-api-openapi.yml
- filename: gitdealflow-com-scout-api-openapi.yml
  format: yaml
  label: GitDealFlow Scout API
  slug: gitdealflow-com-scout-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gitdealflow-com/openapi/gitdealflow-com-scout-api-openapi.yml
- filename: gitdealflow-com-search-api-openapi.yml
  format: yaml
  label: GitDealFlow Search API
  slug: gitdealflow-com-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gitdealflow-com/openapi/gitdealflow-com-search-api-openapi.yml
- filename: gitdealflow-com-signals-api-openapi.yml
  format: yaml
  label: GitDealFlow Signals API
  slug: gitdealflow-com-signals-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gitdealflow-com/openapi/gitdealflow-com-signals-api-openapi.yml
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: conditional
    text: Use automated systems to scrape, crawl, or extract data from the Service beyond normal use.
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
    ai_txt_url: https://gitdealflow.com/ai.txt
    aipref_header: false
    content_signals: false
    llms_txt_url: https://gitdealflow.com/llms.txt
    x-probed: https://gitdealflow.com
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
name: GitDealFlow
provenance_date: '2026-11-09'
provider_name: GitDealFlow
provider_slug: gitdealflow-com
slug: gitdealflow-com-ai-preferences
source_date: '2026-11-09'
source_filename: gitdealflow-com-ai-preferences.yml
source_heading: AI Preferences
source_page: https://gitdealflow.com/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: GitDealFlow\naid: gitdealflow-com\nurl: https://gitdealflow.com/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: conditional\n  text: Use automated systems to scrape, crawl, or extract data from the Service beyond normal use.\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: https://gitdealflow.com/ai.txt\n  llms_txt_url: https://gitdealflow.com/llms.txt\n\
  \  x-probed: https://gitdealflow.com\n"
source_yaml_url: https://artifacts.apis.io/gitdealflow-com/ai-preferences/gitdealflow-com-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from GitDealFlow's own page on 2026-11-09.
synthetic: false
tags:
- Venture Capital
- Deal Flow
- Startups
- GitHub
- Alternative Data
- Investing
- MCP
- Agents
- Developer Tools
- A2A
---
