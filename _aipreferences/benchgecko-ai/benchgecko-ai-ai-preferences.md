---
api_specs:
- filename: benchgecko-ai-gecko-tests-api-openapi.yml
  format: yaml
  label: BenchGecko Gecko Tests API
  slug: benchgecko-ai-gecko-tests-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/benchgecko-ai/openapi/benchgecko-ai-gecko-tests-api-openapi.yml
- filename: benchgecko-ai-models-api-openapi.yml
  format: yaml
  label: BenchGecko Models API
  slug: benchgecko-ai-models-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/benchgecko-ai/openapi/benchgecko-ai-models-api-openapi.yml
- filename: benchgecko-ai-pricing-api-openapi.yml
  format: yaml
  label: BenchGecko Pricing API
  slug: benchgecko-ai-pricing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/benchgecko-ai/openapi/benchgecko-ai-pricing-api-openapi.yml
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: Scrape, crawl, or bulk-download data from BenchGecko without using the official API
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
    llms_txt_url: https://benchgecko.ai/llms.txt
    x-probed: https://benchgecko.ai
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
name: BenchGecko
provenance_date: '2026-11-09'
provider_name: BenchGecko
provider_slug: benchgecko-ai
slug: benchgecko-ai-ai-preferences
source_date: '2026-11-09'
source_filename: benchgecko-ai-ai-preferences.yml
source_heading: AI Preferences
source_page: https://benchgecko.ai/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: BenchGecko\naid: benchgecko-ai\nurl: https://benchgecko.ai/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: Scrape, crawl, or bulk-download data from BenchGecko without using the official API\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://benchgecko.ai/llms.txt\n  x-probed: https://benchgecko.ai\n"
source_yaml_url: https://artifacts.apis.io/benchgecko-ai/ai-preferences/benchgecko-ai-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from BenchGecko's own page on 2026-11-09.
synthetic: false
tags:
- Artificial Intelligence
- Economy
- Dashboards
- Analytics
- Market Intelligence
---
