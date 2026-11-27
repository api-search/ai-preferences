---
api_specs:
- filename: unicorn-screener-agent-api-openapi.yml
  format: yaml
  label: Unicorn Screener Agent API
  slug: unicorn-screener-agent-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/unicorn-screener/openapi/unicorn-screener-agent-api-openapi.yml
- filename: unicorn-screener-autocomplete-api-openapi.yml
  format: yaml
  label: Unicorn Screener Autocomplete API
  slug: unicorn-screener-autocomplete-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/unicorn-screener/openapi/unicorn-screener-autocomplete-api-openapi.yml
- filename: unicorn-screener-request-report-api-openapi.yml
  format: yaml
  label: Unicorn Screener Request Report API
  slug: unicorn-screener-request-report-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/unicorn-screener/openapi/unicorn-screener-request-report-api-openapi.yml
- filename: unicorn-screener-screen-status-api-openapi.yml
  format: yaml
  label: Unicorn Screener Screen Status API
  slug: unicorn-screener-screen-status-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/unicorn-screener/openapi/unicorn-screener-screen-status-api-openapi.yml
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: Scrape, crawl, or automate access to the Service without prior written consent.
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
    content_signals: true
    llms_txt_url: https://unicornscreener.vc/llms.txt
    x-probed: https://unicornscreener.vc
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
name: Unicorn Screener
provenance_date: '2026-11-10'
provider_name: Unicorn Screener
provider_slug: unicorn-screener
slug: unicorn-screener-ai-preferences
source_date: '2026-11-10'
source_filename: unicorn-screener-ai-preferences.yml
source_heading: AI Preferences
source_page: https://unicornscreener.vc/terms-and-conditions
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Unicorn Screener\naid: unicorn-screener\nurl: https://unicornscreener.vc/terms-and-conditions\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: Scrape, crawl, or automate access to the Service without prior written consent.\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: true\n  ai_txt_url: null\n  llms_txt_url: https://unicornscreener.vc/llms.txt\n\
  \  x-probed: https://unicornscreener.vc\n"
source_yaml_url: https://artifacts.apis.io/unicorn-screener/ai-preferences/unicorn-screener-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from Unicorn Screener's own page on 2026-11-10.
synthetic: false
tags:
- Venture Capital
- Startups
- Company Research
- Screening
- Investing
- AI Agents
---
