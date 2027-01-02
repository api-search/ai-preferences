---
api_specs:
- filename: dagger-graph-ql-api-openapi.yml
  format: yaml
  label: Dagger Graph QL API
  slug: dagger-graph-ql-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dagger/openapi/dagger-graph-ql-api-openapi.yml
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: accessing any content available through the Services through any technology or means other than those authorized by us on the Dagger Platform, such as by robot, spider, scraper or other automated means or manual process, for any purpose not authorized in the Agreement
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
    llms_txt_url: https://dagger.io/llms.txt
    x-probed: https://dagger.io
  train_ai:
    stance: conditional
    text: 'Dagger may use De-Identified Data and aggregate data to: (a) analyze, improve, market or develop the Services or new products and services; (b) train predictive models'
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Dagger
provenance_date: '2026-11-09'
provider_name: Dagger
provider_slug: dagger
slug: dagger-ai-preferences
source_date: '2026-11-09'
source_filename: dagger-ai-preferences.yml
source_heading: AI Preferences
source_page: https://dagger.io/legal_pages/terms-of-service/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Dagger\naid: dagger\nurl: https://dagger.io/legal_pages/terms-of-service/\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: conditional\n  text: 'Dagger may use De-Identified Data and aggregate data to: (a) analyze, improve, market or develop the Services\n    or new products and services; (b) train predictive models'\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: accessing any content available through the Services through any technology or means other than those authorized\n\
  \    by us on the Dagger Platform, such as by robot, spider, scraper or other automated means or manual process,\n    for any purpose not authorized in the Agreement\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://dagger.io/llms.txt\n  x-probed: https://dagger.io\n"
source_yaml_url: https://artifacts.apis.io/dagger/ai-preferences/dagger-ai-preferences.yml
stated_fields:
- train_ai
- agent_actions
summary_line: 2 quoted statements, read from Dagger's own page on 2026-11-09.
synthetic: false
tags:
- Build Automation
- Build Kit
- CI/CD
- Containers
- DAG
- Daggerverse
- DevOps
- GraphQL
- Modules
- OCI
- Open Source
- Pipelines
- Programmable Pipelines
- SDK
---
