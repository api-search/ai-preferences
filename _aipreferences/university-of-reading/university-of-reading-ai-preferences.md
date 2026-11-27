---
api_specs:
- filename: university-of-reading-oai-pmh-api-openapi.yml
  format: yaml
  label: University of Reading OAI PMH API
  slug: university-of-reading-oai-pmh-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/university-of-reading/openapi/university-of-reading-oai-pmh-api-openapi.yml
- filename: university-of-reading-repository-api-openapi.yml
  format: yaml
  label: University of Reading Repository API
  slug: university-of-reading-repository-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/university-of-reading/openapi/university-of-reading-repository-api-openapi.yml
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
    text: Personal data, student work, confidential material, unpublished assessment content and sensitive University information must not be entered into unsupported or unapproved AI tools unless University guidance explicitly permits this.
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: null
    x-probed: https://www.reading.ac.uk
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
name: University of Reading
provenance_date: '2026-11-10'
provider_name: University of Reading
provider_slug: university-of-reading
slug: university-of-reading-ai-preferences
source_date: '2026-11-10'
source_filename: university-of-reading-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.reading.ac.uk/cqsd/artificial-intelligence
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: University of Reading\naid: university-of-reading\nurl: https://www.reading.ac.uk/cqsd/artificial-intelligence\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: conditional\n  text: Personal data, student work, confidential material, unpublished assessment content and sensitive University\n    information must not be entered into unsupported or unapproved AI tools unless University guidance explicitly\n    permits this.\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: unstated\n  text: null\n\
  agent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://www.reading.ac.uk\n"
source_yaml_url: https://artifacts.apis.io/university-of-reading/ai-preferences/university-of-reading-ai-preferences.yml
stated_fields:
- ai_use
summary_line: 1 quoted statement, read from University of Reading's own page on 2026-11-10.
synthetic: false
tags:
- University
- Higher Education
- Education
- Research
- Research Repository
- Research Data
- Open Access
- OAI-PMH
- Metadata
- Identity Federation
- Course Catalog
- Library
- Climate Data
- United Kingdom
- England
---
