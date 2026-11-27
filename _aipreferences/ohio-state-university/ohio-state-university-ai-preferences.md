---
api_specs:
- filename: ohio-state-university-classes-api-openapi.yml
  format: yaml
  label: Ohio State University Classes API
  slug: ohio-state-university-classes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ohio-state-university/openapi/ohio-state-university-classes-api-openapi.yml
- filename: ohio-state-university-events-api-openapi.yml
  format: yaml
  label: Ohio State University Events API
  slug: ohio-state-university-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ohio-state-university/openapi/ohio-state-university-events-api-openapi.yml
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: conditional
    text: Research involving export control projects must be described in a Technology Control Plan and may not use cloud-based systems or software, which includes AI agents, without the approval of the Export Control office.
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: conditional
    text: Best practices involve the use of institutional AI-approved tools for S1 (public) and S2 (internal) institutional data.
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: null
    x-probed: https://www.osu.edu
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
name: Ohio State University
provenance_date: '2026-11-10'
provider_name: Ohio State University
provider_slug: ohio-state-university
slug: ohio-state-university-ai-preferences
source_date: '2026-11-10'
source_filename: ohio-state-university-ai-preferences.yml
source_heading: AI Preferences
source_page: https://ohiostateresearch.knowledgebase.co/article/artificial-intelligence-40;ai-41;-in-research-guidelines-126.html
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Ohio State University\naid: ohio-state-university\nurl: https://ohiostateresearch.knowledgebase.co/article/artificial-intelligence-40;ai-41;-in-research-guidelines-126.html\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: conditional\n  text: Best practices involve the use of institutional AI-approved tools for S1 (public) and S2 (internal) institutional\n    data.\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: conditional\n  text: Research involving export control projects must be described\
  \ in a Technology Control Plan and may not use\n    cloud-based systems or software, which includes AI agents, without the approval of the Export Control office.\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://www.osu.edu\n"
source_yaml_url: https://artifacts.apis.io/ohio-state-university/ai-preferences/ohio-state-university-ai-preferences.yml
stated_fields:
- ai_use
- agent_actions
summary_line: 2 quoted statements, read from Ohio State University's own page on 2026-11-10.
synthetic: false
tags:
- University
- Higher Education
- Education
- United States
- Public Research University
- Course Catalog
- Open Data
- Research Data
- Institutional Repository
- Library
- Identity Federation
- Open Access
---
