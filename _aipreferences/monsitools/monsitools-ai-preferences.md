---
api_specs:
- filename: monsitools-api-tools-json-api-openapi.yml
  format: yaml
  label: MonsiTools Api Tools.json API
  slug: monsitools-api-tools-json-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/monsitools/openapi/monsitools-api-tools-json-api-openapi.yml
- filename: monsitools-calculate-api-openapi.yml
  format: yaml
  label: MonsiTools Calculate API
  slug: monsitools-calculate-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/monsitools/openapi/monsitools-calculate-api-openapi.yml
- filename: monsitools-keys-api-openapi.yml
  format: yaml
  label: MonsiTools Keys API
  slug: monsitools-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/monsitools/openapi/monsitools-keys-api-openapi.yml
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: Attempt to scrape, reverse-engineer, copy, or duplicate the underlying logic, code, or design of our calculators and tools.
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
    llms_txt_url: https://monsitools.com/llms.txt
    x-probed: https://monsitools.com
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
name: MonsiTools
provenance_date: '2026-11-10'
provider_name: MonsiTools
provider_slug: monsitools
slug: monsitools-ai-preferences
source_date: '2026-11-10'
source_filename: monsitools-ai-preferences.yml
source_heading: AI Preferences
source_page: https://monsitools.com/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: MonsiTools\naid: monsitools\nurl: https://monsitools.com/terms\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: Attempt to scrape, reverse-engineer, copy, or duplicate the underlying logic, code, or design of our calculators\n    and tools.\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://monsitools.com/llms.txt\n\
  \  x-probed: https://monsitools.com\n"
source_yaml_url: https://artifacts.apis.io/monsitools/ai-preferences/monsitools-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from MonsiTools's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Calculators
- Finance
- Workflows
- MCP
- Data Tools
---
