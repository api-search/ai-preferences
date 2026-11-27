---
api_specs:
- filename: airops-agent-api-openapi.yml
  format: yaml
  label: AirOps Agent API
  slug: airops-agent-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/airops/openapi/airops-agent-api-openapi.yml
- filename: airops-analytics-api-openapi.yml
  format: yaml
  label: AirOps Analytics API
  slug: airops-analytics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/airops/openapi/airops-analytics-api-openapi.yml
- filename: airops-answers-api-openapi.yml
  format: yaml
  label: AirOps Answers API
  slug: airops-answers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/airops/openapi/airops-answers-api-openapi.yml
- filename: airops-apps-api-openapi.yml
  format: yaml
  label: AirOps Apps API
  slug: airops-apps-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/airops/openapi/airops-apps-api-openapi.yml
- filename: airops-brand-kits-api-openapi.yml
  format: yaml
  label: AirOps Brand Kits API
  slug: airops-brand-kits-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/airops/openapi/airops-brand-kits-api-openapi.yml
- filename: airops-citations-api-openapi.yml
  format: yaml
  label: AirOps Citations API
  slug: airops-citations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/airops/openapi/airops-citations-api-openapi.yml
- filename: airops-competitors-api-openapi.yml
  format: yaml
  label: AirOps Competitors API
  slug: airops-competitors-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/airops/openapi/airops-competitors-api-openapi.yml
- filename: airops-content-updates-api-openapi.yml
  format: yaml
  label: AirOps Content Updates API
  slug: airops-content-updates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/airops/openapi/airops-content-updates-api-openapi.yml
- filename: airops-executions-api-openapi.yml
  format: yaml
  label: AirOps Executions API
  slug: airops-executions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/airops/openapi/airops-executions-api-openapi.yml
- filename: airops-files-api-openapi.yml
  format: yaml
  label: AirOps Files API
  slug: airops-files-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/airops/openapi/airops-files-api-openapi.yml
- filename: airops-grids-api-openapi.yml
  format: yaml
  label: AirOps Grids API
  slug: airops-grids-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/airops/openapi/airops-grids-api-openapi.yml
- filename: airops-memory-stores-api-openapi.yml
  format: yaml
  label: AirOps Memory Stores API
  slug: airops-memory-stores-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/airops/openapi/airops-memory-stores-api-openapi.yml
- filename: airops-personas-api-openapi.yml
  format: yaml
  label: AirOps Personas API
  slug: airops-personas-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/airops/openapi/airops-personas-api-openapi.yml
- filename: airops-prompts-api-openapi.yml
  format: yaml
  label: AirOps Prompts API
  slug: airops-prompts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/airops/openapi/airops-prompts-api-openapi.yml
- filename: airops-sentiment-theme-answers-api-openapi.yml
  format: yaml
  label: AirOps Sentiment Theme Answers API
  slug: airops-sentiment-theme-answers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/airops/openapi/airops-sentiment-theme-answers-api-openapi.yml
- filename: airops-tags-api-openapi.yml
  format: yaml
  label: AirOps Tags API
  slug: airops-tags-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/airops/openapi/airops-tags-api-openapi.yml
- filename: airops-topics-api-openapi.yml
  format: yaml
  label: AirOps Topics API
  slug: airops-topics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/airops/openapi/airops-topics-api-openapi.yml
- filename: airops-web-pages-api-openapi.yml
  format: yaml
  label: AirOps Web Pages API
  slug: airops-web-pages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/airops/openapi/airops-web-pages-api-openapi.yml
claim_count: 3
description: ''
doc:
  agent_actions:
    stance: conditional
    text: using any automated system, including without limitation
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: allowed
    text: Certain features of the Services use artificial intelligence models, tools, and other technology
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: null
    x-probed: https://www.airops.com
  train_ai:
    stance: prohibited
    text: AirOps will not use your User Content, Output, or other Customer Content to train, improve or develop its Services.
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: AirOps
provenance_date: '2026-11-09'
provider_name: AirOps
provider_slug: airops
slug: airops-ai-preferences
source_date: '2026-11-09'
source_filename: airops-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.airops.com/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: AirOps\naid: airops\nurl: https://www.airops.com/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: AirOps will not use your User Content, Output, or other Customer Content to train, improve or develop its\n    Services.\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: allowed\n  text: Certain features of the Services use artificial intelligence models, tools, and other technology\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: conditional\n  text: using any automated system, including without limitation\nagent_purchases:\n  stance:\
  \ unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://www.airops.com\n"
source_yaml_url: https://artifacts.apis.io/airops/ai-preferences/airops-ai-preferences.yml
stated_fields:
- train_ai
- ai_use
- agent_actions
summary_line: 3 quoted statements, read from AirOps's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Application
- Artificial Intelligence
- Content
- SEO
- Answer Engine Optimization
- Generative Engine Optimization
- Workflows
- MCP
- Analytics
- Agent Skills
- OpenAPI
- Knowledge Base
- Content Marketing
- Citations
---
