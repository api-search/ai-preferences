---
api_specs:
- filename: university-of-gottingen-iiif-image-api-openapi.yml
  format: yaml
  label: University of Göttingen IIIF Image API
  slug: university-of-gottingen-iiif-image-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/university-of-gottingen/openapi/university-of-gottingen-iiif-image-api-openapi.yml
- filename: university-of-gottingen-iiif-presentation-api-openapi.yml
  format: yaml
  label: University of Göttingen IIIF Presentation API
  slug: university-of-gottingen-iiif-presentation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/university-of-gottingen/openapi/university-of-gottingen-iiif-presentation-api-openapi.yml
- filename: university-of-gottingen-oai-pmh-api-openapi.yml
  format: yaml
  label: University of Göttingen OAI PMH API
  slug: university-of-gottingen-oai-pmh-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/university-of-gottingen/openapi/university-of-gottingen-oai-pmh-api-openapi.yml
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
    stance: allowed
    text: Vor dem Hintergrund der seit 2023 gemachten Erfahrungen mit KI-Modellen in Studium und Lehre bestärkt die Universität ihre Empfehlung, diese weitestgehend in die Lehre zu integrieren und die Nutzung durch Lehrende und Studierende zu fördern.
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: null
    x-probed: https://www.uni-goettingen.de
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
name: University of Göttingen
provenance_date: '2026-11-10'
provider_name: University of Göttingen
provider_slug: university-of-gottingen
slug: university-of-gottingen-ai-preferences
source_date: '2026-11-10'
source_filename: university-of-gottingen-ai-preferences.yml
source_heading: AI Preferences
source_page: https://uni-goettingen.de/de/umgang+mit+ki-modellen+in+studium+und+lehre/674738.html
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: University of Göttingen\naid: university-of-gottingen\nurl: https://uni-goettingen.de/de/umgang+mit+ki-modellen+in+studium+und+lehre/674738.html\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: allowed\n  text: Vor dem Hintergrund der seit 2023 gemachten Erfahrungen mit KI-Modellen in Studium und Lehre bestärkt die\n    Universität ihre Empfehlung, diese weitestgehend in die Lehre zu integrieren und die Nutzung durch Lehrende\n    und Studierende zu fördern.\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n\
  \  stance: unstated\n  text: null\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://www.uni-goettingen.de\n"
source_yaml_url: https://artifacts.apis.io/university-of-gottingen/ai-preferences/university-of-gottingen-ai-preferences.yml
stated_fields:
- ai_use
summary_line: 1 quoted statement, read from University of Göttingen's own page on 2026-11-10.
synthetic: false
tags:
- University
- Higher Education
- Education
- Germany
- German U15
- Public Research University
- Research Data
- Digital Library
- IIIF
- OAI-PMH
- Identity Federation
- Research Repository
---
