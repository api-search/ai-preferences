---
api_specs:
- filename: karma-domains-domains-api-openapi.yml
  format: yaml
  label: Karma.Domains Domains API
  slug: karma-domains-domains-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/karma-domains/openapi/karma-domains-domains-api-openapi.yml
- filename: karma-domains-reports-api-openapi.yml
  format: yaml
  label: Karma.Domains Reports API
  slug: karma-domains-reports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/karma-domains/openapi/karma-domains-reports-api-openapi.yml
- filename: karma-domains-user-api-openapi.yml
  format: yaml
  label: Karma.Domains User API
  slug: karma-domains-user-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/karma-domains/openapi/karma-domains-user-api-openapi.yml
- filename: karma-domains-webhooks-api-openapi.yml
  format: yaml
  label: Karma.Domains Webhooks API
  slug: karma-domains-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/karma-domains/openapi/karma-domains-webhooks-api-openapi.yml
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: The User agrees not to use bots, scrapers, scripts, headless browsers, browser extensions, or any other software or automated means to access, download, crawl, query, or process the Website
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
    llms_txt_url: https://karma.domains/llms.txt
    x-probed: https://karma.domains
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
name: Karma.Domains
provenance_date: '2026-11-09'
provider_name: Karma.Domains
provider_slug: karma-domains
slug: karma-domains-ai-preferences
source_date: '2026-11-09'
source_filename: karma-domains-ai-preferences.yml
source_heading: AI Preferences
source_page: https://karma.domains/legal/terms.html
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Karma.Domains\naid: karma-domains\nurl: https://karma.domains/legal/terms.html\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: The User agrees not to use bots, scrapers, scripts, headless browsers, browser extensions, or any other\n    software or automated means to access, download, crawl, query, or process the Website\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header:\
  \ false\n  content_signals: true\n  ai_txt_url: null\n  llms_txt_url: https://karma.domains/llms.txt\n  x-probed: https://karma.domains\n"
source_yaml_url: https://artifacts.apis.io/karma-domains/ai-preferences/karma-domains-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from Karma.Domains's own page on 2026-11-09.
synthetic: false
tags:
- Company
- SEO
- Domains
- Data
---
