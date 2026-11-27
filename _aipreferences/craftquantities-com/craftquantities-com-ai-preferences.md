---
api_specs:
- filename: craftquantities-com-agent-tools-api-openapi.yml
  format: yaml
  label: Craft Quantities Agent tools API
  slug: craftquantities-com-agent-tools-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/craftquantities-com/openapi/craftquantities-com-agent-tools-api-openapi.yml
- filename: craftquantities-com-benchmark-api-openapi.yml
  format: yaml
  label: Craft Quantities Benchmark API
  slug: craftquantities-com-benchmark-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/craftquantities-com/openapi/craftquantities-com-benchmark-api-openapi.yml
- filename: craftquantities-com-calculators-api-openapi.yml
  format: yaml
  label: Craft Quantities Calculators API
  slug: craftquantities-com-calculators-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/craftquantities-com/openapi/craftquantities-com-calculators-api-openapi.yml
- filename: craftquantities-com-cutting-api-openapi.yml
  format: yaml
  label: Craft Quantities Cutting API
  slug: craftquantities-com-cutting-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/craftquantities-com/openapi/craftquantities-com-cutting-api-openapi.yml
- filename: craftquantities-com-diagnoses-and-documents-api-openapi.yml
  format: yaml
  label: Craft Quantities Diagnoses and documents API
  slug: craftquantities-com-diagnoses-and-documents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/craftquantities-com/openapi/craftquantities-com-diagnoses-and-documents-api-openapi.yml
- filename: craftquantities-com-discovery-api-openapi.yml
  format: yaml
  label: Craft Quantities Discovery API
  slug: craftquantities-com-discovery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/craftquantities-com/openapi/craftquantities-com-discovery-api-openapi.yml
- filename: craftquantities-com-house-and-canvas-api-openapi.yml
  format: yaml
  label: Craft Quantities House and canvas API
  slug: craftquantities-com-house-and-canvas-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/craftquantities-com/openapi/craftquantities-com-house-and-canvas-api-openapi.yml
- filename: craftquantities-com-planner-api-openapi.yml
  format: yaml
  label: Craft Quantities Planner API
  slug: craftquantities-com-planner-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/craftquantities-com/openapi/craftquantities-com-planner-api-openapi.yml
- filename: craftquantities-com-project-files-api-openapi.yml
  format: yaml
  label: Craft Quantities Project files API
  slug: craftquantities-com-project-files-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/craftquantities-com/openapi/craftquantities-com-project-files-api-openapi.yml
- filename: craftquantities-com-quotes-api-openapi.yml
  format: yaml
  label: Craft Quantities Quotes API
  slug: craftquantities-com-quotes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/craftquantities-com/openapi/craftquantities-com-quotes-api-openapi.yml
- filename: craftquantities-com-solve-backwards-api-openapi.yml
  format: yaml
  label: Craft Quantities Solve backwards API
  slug: craftquantities-com-solve-backwards-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/craftquantities-com/openapi/craftquantities-com-solve-backwards-api-openapi.yml
- filename: craftquantities-com-takeoffs-api-openapi.yml
  format: yaml
  label: Craft Quantities Takeoffs API
  slug: craftquantities-com-takeoffs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/craftquantities-com/openapi/craftquantities-com-takeoffs-api-openapi.yml
- filename: craftquantities-com-units-api-openapi.yml
  format: yaml
  label: Craft Quantities Units API
  slug: craftquantities-com-units-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/craftquantities-com/openapi/craftquantities-com-units-api-openapi.yml
- filename: craftquantities-com-worked-examples-api-openapi.yml
  format: yaml
  label: Craft Quantities Worked examples API
  slug: craftquantities-com-worked-examples-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/craftquantities-com/openapi/craftquantities-com-worked-examples-api-openapi.yml
claim_count: 2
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
    text: search engines and AI assistants may index, read, cite and learn from them, as robots.txt sets out.
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: https://craftquantities.com/llms.txt
    x-probed: https://craftquantities.com
  train_ai:
    stance: allowed
    text: search engines and AI assistants may index, read, cite and learn from them, as robots.txt sets out.
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Craft Quantities
provenance_date: '2026-11-09'
provider_name: Craft Quantities
provider_slug: craftquantities-com
slug: craftquantities-com-ai-preferences
source_date: '2026-11-09'
source_filename: craftquantities-com-ai-preferences.yml
source_heading: AI Preferences
source_page: https://craftquantities.com/terms/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Craft Quantities\naid: craftquantities-com\nurl: https://craftquantities.com/terms/\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: allowed\n  text: search engines and AI assistants may index, read, cite and learn from them, as robots.txt sets out.\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: allowed\n  text: search engines and AI assistants may index, read, cite and learn from them, as robots.txt sets out.\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: unstated\n  text: null\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header:\
  \ false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://craftquantities.com/llms.txt\n  x-probed: https://craftquantities.com\n"
source_yaml_url: https://artifacts.apis.io/craftquantities-com/ai-preferences/craftquantities-com-ai-preferences.yml
stated_fields:
- train_ai
- ai_use
summary_line: 2 quoted statements, read from Craft Quantities's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Construction
- Calculators
- Estimating
- Building Materials
- Open Data
- MCP
---
