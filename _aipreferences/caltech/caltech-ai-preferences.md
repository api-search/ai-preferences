---
api_specs:
- filename: caltech-dataselect-api-openapi.yml
  format: yaml
  label: California Institute of Technology Data Select API
  slug: caltech-dataselect-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/caltech/openapi/caltech-dataselect-api-openapi.yml
- filename: caltech-event-api-openapi.yml
  format: yaml
  label: California Institute of Technology Event API
  slug: caltech-event-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/caltech/openapi/caltech-event-api-openapi.yml
- filename: caltech-records-api-openapi.yml
  format: yaml
  label: California Institute of Technology Records API
  slug: caltech-records-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/caltech/openapi/caltech-records-api-openapi.yml
- filename: caltech-station-api-openapi.yml
  format: yaml
  label: California Institute of Technology Station API
  slug: caltech-station-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/caltech/openapi/caltech-station-api-openapi.yml
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: conditional
    text: Only Caltech-approved integrations should be used to connect GenAI services to Caltech information, applications, or systems.
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: conditional
    text: For Caltech work, use Caltech-managed, contract-approved, or SSO-protected GenAI services appropriate for your data and use case.
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: null
    x-probed: https://www.caltech.edu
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
name: California Institute of Technology
provenance_date: '2026-11-09'
provider_name: California Institute of Technology
provider_slug: caltech
slug: caltech-ai-preferences
source_date: '2026-11-09'
source_filename: caltech-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.imss.caltech.edu/services/ai
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: California Institute of Technology\naid: caltech\nurl: https://www.imss.caltech.edu/services/ai\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: conditional\n  text: For Caltech work, use Caltech-managed, contract-approved, or SSO-protected GenAI services appropriate for\n    your data and use case.\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: conditional\n  text: Only Caltech-approved integrations should be used to connect GenAI services to Caltech information, applications,\n    or\
  \ systems.\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://www.caltech.edu\n"
source_yaml_url: https://artifacts.apis.io/caltech/ai-preferences/caltech-ai-preferences.yml
stated_fields:
- ai_use
- agent_actions
summary_line: 2 quoted statements, read from California Institute of Technology's own page on 2026-11-09.
synthetic: false
tags:
- University
- Higher Education
- Education
- Private Research University
- Institute of Technology
- United States
- California
- Research Data
- Open Data
- Research Repository
- Identity Federation
- Astronomy
- Seismology
- Research Computing
- OAI-PMH
---
