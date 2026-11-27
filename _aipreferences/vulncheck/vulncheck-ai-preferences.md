---
api_specs:
- filename: vulncheck-endpoints-api-openapi.yml
  format: yaml
  label: VulnCheck Endpoints API
  slug: vulncheck-endpoints-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vulncheck/openapi/vulncheck-endpoints-api-openapi.yml
- filename: vulncheck-indices-api-openapi.yml
  format: yaml
  label: VulnCheck Indices API
  slug: vulncheck-indices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vulncheck/openapi/vulncheck-indices-api-openapi.yml
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: You may not “crawl,” “scrape,” or “spider” any portion of the Site (through use of manual or automated means).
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
    llms_txt_url: https://www.vulncheck.com/llms.txt
    x-probed: https://www.vulncheck.com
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
name: VulnCheck
provenance_date: '2026-11-10'
provider_name: VulnCheck
provider_slug: vulncheck
slug: vulncheck-ai-preferences
source_date: '2026-11-10'
source_filename: vulncheck-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.vulncheck.com/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: VulnCheck\naid: vulncheck\nurl: https://www.vulncheck.com/terms\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: You may not “crawl,” “scrape,” or “spider” any portion of the Site (through use of manual or automated means).\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://www.vulncheck.com/llms.txt\n\
  \  x-probed: https://www.vulncheck.com\n"
source_yaml_url: https://artifacts.apis.io/vulncheck/ai-preferences/vulncheck-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from VulnCheck's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Security
- Vulnerability Intelligence
- Exploit Intelligence
- Threat Intelligence
- Cybersecurity
- CVE
- Vulnerability Management
- Data
---
