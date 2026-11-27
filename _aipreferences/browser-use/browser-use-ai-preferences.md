---
api_specs:
- filename: browser-use-browsers-api-openapi.yml
  format: yaml
  label: Browser Use Browsers API
  slug: browser-use-browsers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/browser-use/openapi/browser-use-browsers-api-openapi.yml
- filename: browser-use-profiles-api-openapi.yml
  format: yaml
  label: Browser Use Profiles API
  slug: browser-use-profiles-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/browser-use/openapi/browser-use-profiles-api-openapi.yml
- filename: browser-use-runs-api-openapi.yml
  format: yaml
  label: Browser Use Runs API
  slug: browser-use-runs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/browser-use/openapi/browser-use-runs-api-openapi.yml
- filename: browser-use-sessions-api-openapi.yml
  format: yaml
  label: Browser Use Sessions API
  slug: browser-use-sessions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/browser-use/openapi/browser-use-sessions-api-openapi.yml
- filename: browser-use-workspaces-api-openapi.yml
  format: yaml
  label: Browser Use Workspaces API
  slug: browser-use-workspaces-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/browser-use/openapi/browser-use-workspaces-api-openapi.yml
- filename: browser-use-extensions-api-openapi.yml
  format: yaml
  label: Browser Use Extensions API
  slug: browser-use-extensions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/browser-use/openapi/browser-use-extensions-api-openapi.yml
- filename: browser-use-integrations-api-openapi.yml
  format: yaml
  label: Browser Use Integrations API
  slug: browser-use-integrations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/browser-use/openapi/browser-use-integrations-api-openapi.yml
- filename: browser-use-wallets-api-openapi.yml
  format: yaml
  label: Browser Use Wallets API
  slug: browser-use-wallets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/browser-use/openapi/browser-use-wallets-api-openapi.yml
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: engage in or use any data mining, robots, scraping, or similar data gathering or extraction methods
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
    llms_txt_url: https://browser-use.com/llms.txt
    x-probed: https://browser-use.com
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
name: Browser Use
provenance_date: '2026-11-09'
provider_name: Browser Use
provider_slug: browser-use
slug: browser-use-ai-preferences
source_date: '2026-11-09'
source_filename: browser-use-ai-preferences.yml
source_heading: AI Preferences
source_page: https://browser-use.com/legal/terms-of-service
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Browser Use\naid: browser-use\nurl: https://browser-use.com/legal/terms-of-service\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: engage in or use any data mining, robots, scraping, or similar data gathering or extraction methods\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: true\n  ai_txt_url: null\n  llms_txt_url: https://browser-use.com/llms.txt\n\
  \  x-probed: https://browser-use.com\n"
source_yaml_url: https://artifacts.apis.io/browser-use/ai-preferences/browser-use-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from Browser Use's own page on 2026-11-09.
synthetic: false
tags:
- AI Automation
- Browser Automation
- Web Agents
- Web Scraping
- Agent Infrastructure
- MCP
- Cloud Browser
- A2A
---
