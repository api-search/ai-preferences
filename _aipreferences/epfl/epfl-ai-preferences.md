---
api_specs:
- filename: epfl-actu.yaml
  format: yaml
  label: EPFL Actu News API
  slug: actu-news-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/epfl/openapi/_original/epfl-actu.yaml
- filename: epfl-memento.yaml
  format: yaml
  label: EPFL Memento Events API
  slug: memento-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/epfl/openapi/_original/epfl-memento.yaml
- filename: epfl-primers-api-openapi.yml
  format: yaml
  label: EPFL Primers API
  slug: epfl-primers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/epfl/openapi/epfl-primers-api-openapi.yml
claim_count: 1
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
    stance: conditional
    text: when the appropriate level of data protection is ensured , AI tools can, in principle, be used for processing regulated data
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: null
    x-probed: https://www.epfl.ch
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
name: EPFL
provenance_date: '2026-11-09'
provider_name: EPFL
provider_slug: epfl
slug: epfl-ai-preferences
source_date: '2026-11-09'
source_filename: epfl-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.epfl.ch/education/teaching/index-html/ai-teaching/guidelines-for-the-use-of-ai-in-teaching-at-epfl/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: EPFL\naid: epfl\nurl: https://www.epfl.ch/education/teaching/index-html/ai-teaching/guidelines-for-the-use-of-ai-in-teaching-at-epfl/\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: conditional\n  text: when the appropriate level of data protection is ensured , AI tools can, in principle, be used for processing\n    regulated data\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: unstated\n  text: null\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n\
  \  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://www.epfl.ch\n"
source_yaml_url: https://artifacts.apis.io/epfl/ai-preferences/epfl-ai-preferences.yml
stated_fields:
- ai_use
summary_line: 1 quoted statement, read from EPFL's own page on 2026-11-09.
synthetic: false
tags:
- University
- Higher Education
- Education
- Technical University
- Research
- Research Repository
- Open Access
- Identity Federation
- News
- Event
- Switzerland
- Europe
---
