---
api_specs:
- filename: bitcoinyield-offers-api-openapi.yml
  format: yaml
  label: BitcoinYield Offers API
  slug: bitcoinyield-offers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bitcoinyield/openapi/bitcoinyield-offers-api-openapi.yml
- filename: bitcoinyield-prices-api-openapi.yml
  format: yaml
  label: BitcoinYield Prices API
  slug: bitcoinyield-prices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bitcoinyield/openapi/bitcoinyield-prices-api-openapi.yml
- filename: bitcoinyield-yields-api-openapi.yml
  format: yaml
  label: BitcoinYield Yields API
  slug: bitcoinyield-yields-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bitcoinyield/openapi/bitcoinyield-yields-api-openapi.yml
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: conditional
    text: use any automated means, such as bots, scrapers, or crawlers, to access or collect data from the Service, except as expressly permitted by us (including through the public API, MCP server and embeds described in Section 7) or by applicable law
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
    llms_txt_url: https://bitcoinyield.co/llms.txt
    x-probed: https://bitcoinyield.co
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
name: BitcoinYield
provenance_date: '2026-11-09'
provider_name: BitcoinYield
provider_slug: bitcoinyield
slug: bitcoinyield-ai-preferences
source_date: '2026-11-09'
source_filename: bitcoinyield-ai-preferences.yml
source_heading: AI Preferences
source_page: https://bitcoinyield.co/legal/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: BitcoinYield\naid: bitcoinyield\nurl: https://bitcoinyield.co/legal/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: conditional\n  text: use any automated means, such as bots, scrapers, or crawlers, to access or collect data from the Service,\n    except as expressly permitted by us (including through the public API, MCP server and embeds described in Section\n    7) or by applicable law\nagent_purchases:\n \
  \ stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://bitcoinyield.co/llms.txt\n  x-probed: https://bitcoinyield.co\n"
source_yaml_url: https://artifacts.apis.io/bitcoinyield/ai-preferences/bitcoinyield-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from BitcoinYield's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Cryptocurrency
- Yield
- Finance
---
