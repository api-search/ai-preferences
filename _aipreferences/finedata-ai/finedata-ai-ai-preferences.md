---
api_specs:
- filename: finedata-ai-api-keys-api-openapi.yml
  format: yaml
  label: finedata-ai API Keys API
  slug: finedata-ai-api-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/finedata-ai/openapi/finedata-ai-api-keys-api-openapi.yml
- filename: finedata-ai-async-scraping-api-openapi.yml
  format: yaml
  label: finedata-ai Async Scraping API
  slug: finedata-ai-async-scraping-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/finedata-ai/openapi/finedata-ai-async-scraping-api-openapi.yml
- filename: finedata-ai-google-serp-api-openapi.yml
  format: yaml
  label: finedata-ai Google SERP API
  slug: finedata-ai-google-serp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/finedata-ai/openapi/finedata-ai-google-serp-api-openapi.yml
- filename: finedata-ai-oauth-api-openapi.yml
  format: yaml
  label: finedata-ai OAuth API
  slug: finedata-ai-oauth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/finedata-ai/openapi/finedata-ai-oauth-api-openapi.yml
- filename: finedata-ai-plans-api-openapi.yml
  format: yaml
  label: finedata-ai Plans API
  slug: finedata-ai-plans-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/finedata-ai/openapi/finedata-ai-plans-api-openapi.yml
- filename: finedata-ai-proxy-profiles-byop-api-openapi.yml
  format: yaml
  label: finedata-ai Proxy Profiles (BYOP) API
  slug: finedata-ai-proxy-profiles-byop-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/finedata-ai/openapi/finedata-ai-proxy-profiles-byop-api-openapi.yml
- filename: finedata-ai-user-api-openapi.yml
  format: yaml
  label: finedata-ai User API
  slug: finedata-ai-user-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/finedata-ai/openapi/finedata-ai-user-api-openapi.yml
- filename: finedata-ai-user-statistics-api-openapi.yml
  format: yaml
  label: finedata-ai User Statistics API
  slug: finedata-ai-user-statistics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/finedata-ai/openapi/finedata-ai-user-statistics-api-openapi.yml
- filename: finedata-ai-web-scraping-api-openapi.yml
  format: yaml
  label: finedata-ai Web Scraping API
  slug: finedata-ai-web-scraping-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/finedata-ai/openapi/finedata-ai-web-scraping-api-openapi.yml
claim_count: 3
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
    text: Our Service includes AI-powered data extraction features that use large language models (LLMs) to parse and structure web page content on your behalf.
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: true
    llms_txt_url: https://finedata.ai/llms.txt
    x-probed: https://finedata.ai
  train_ai:
    stance: prohibited
    text: No model training on your data. We do not use the content of your API requests or responses to train, fine-tune, or improve any machine learning or AI models.
  train_genai:
    stance: prohibited
    text: We do not use the content of your API requests or responses to train, fine-tune, or improve any machine learning or AI models.
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: finedata-ai
provenance_date: '2026-11-09'
provider_name: finedata-ai
provider_slug: finedata-ai
slug: finedata-ai-ai-preferences
source_date: '2026-11-09'
source_filename: finedata-ai-ai-preferences.yml
source_heading: AI Preferences
source_page: https://finedata.ai/legal/terms/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: finedata-ai\naid: finedata-ai\nurl: https://finedata.ai/legal/terms/\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: No model training on your data. We do not use the content of your API requests or responses to train, fine-tune,\n    or improve any machine learning or AI models.\ntrain_genai:\n  stance: prohibited\n  text: We do not use the content of your API requests or responses to train, fine-tune, or improve any machine\n    learning or AI models.\nai_use:\n  stance: allowed\n  text: Our Service includes AI-powered data extraction features that use large language models (LLMs) to\
  \ parse\n    and structure web page content on your behalf.\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: unstated\n  text: null\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: true\n  ai_txt_url: null\n  llms_txt_url: https://finedata.ai/llms.txt\n  x-probed: https://finedata.ai\n"
source_yaml_url: https://artifacts.apis.io/finedata-ai/ai-preferences/finedata-ai-ai-preferences.yml
stated_fields:
- train_ai
- train_genai
- ai_use
summary_line: 3 quoted statements, read from finedata-ai's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Artificial Intelligence
- Web Scraping
- Data Extraction
- MCP
- LLM
---
