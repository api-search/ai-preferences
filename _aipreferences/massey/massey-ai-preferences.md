---
api_specs:
- filename: massey-core-api-openapi.yml
  format: yaml
  label: Massey University Core API
  slug: massey-core-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/massey/openapi/massey-core-api-openapi.yml
- filename: massey-discovery-api-openapi.yml
  format: yaml
  label: Massey University Discovery API
  slug: massey-discovery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/massey/openapi/massey-discovery-api-openapi.yml
- filename: massey-news-api-openapi.yml
  format: yaml
  label: Massey University News API
  slug: massey-news-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/massey/openapi/massey-news-api-openapi.yml
- filename: massey-root-api-openapi.yml
  format: yaml
  label: Massey University Root API
  slug: massey-root-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/massey/openapi/massey-root-api-openapi.yml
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
    text: Depending on the course, you may be able to use Generative AI in some of the following ways.
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: null
    x-probed: https://www.massey.ac.nz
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
name: Massey University
provenance_date: '2026-11-10'
provider_name: Massey University
provider_slug: massey
slug: massey-ai-preferences
source_date: '2026-11-10'
source_filename: massey-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.massey.ac.nz/study/study-and-assignment-support-and-guides/academic-integrity-student-guide/artificial-intelligence-ai-usage-and-detection/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Massey University\naid: massey\nurl: https://www.massey.ac.nz/study/study-and-assignment-support-and-guides/academic-integrity-student-guide/artificial-intelligence-ai-usage-and-detection/\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: conditional\n  text: Depending on the course, you may be able to use Generative AI in some of the following ways.\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: unstated\n  text: null\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header:\
  \ false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://www.massey.ac.nz\n"
source_yaml_url: https://artifacts.apis.io/massey/ai-preferences/massey-ai-preferences.yml
stated_fields:
- ai_use
summary_line: 1 quoted statement, read from Massey University's own page on 2026-11-10.
synthetic: false
tags:
- Education
- Higher Education
- University
- New Zealand
- Research
- Research Data
- Open Access
- Institutional Repository
- OAI-PMH
- DSpace
- Identity Federation
- Shibboleth
- SAML
- DataCite
- Crossref
- Library
---
