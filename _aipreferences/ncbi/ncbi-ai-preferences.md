---
api_specs:
- filename: ncbi-biosample-api-openapi.yml
  format: yaml
  label: National Center for Biotechnology Information (NCBI) BioSample API
  slug: ncbi-biosample-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ncbi/openapi/ncbi-biosample-api-openapi.yml
- filename: ncbi-gene-api-openapi.yml
  format: yaml
  label: National Center for Biotechnology Information (NCBI) Gene API
  slug: ncbi-gene-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ncbi/openapi/ncbi-gene-api-openapi.yml
- filename: ncbi-genome-api-openapi.yml
  format: yaml
  label: National Center for Biotechnology Information (NCBI) Genome API
  slug: ncbi-genome-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ncbi/openapi/ncbi-genome-api-openapi.yml
- filename: ncbi-organelle-api-openapi.yml
  format: yaml
  label: National Center for Biotechnology Information (NCBI) Organelle API
  slug: ncbi-organelle-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ncbi/openapi/ncbi-organelle-api-openapi.yml
- filename: ncbi-prokaryote-api-openapi.yml
  format: yaml
  label: National Center for Biotechnology Information (NCBI) Prokaryote API
  slug: ncbi-prokaryote-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ncbi/openapi/ncbi-prokaryote-api-openapi.yml
- filename: ncbi-taxonomy-api-openapi.yml
  format: yaml
  label: National Center for Biotechnology Information (NCBI) Taxonomy API
  slug: ncbi-taxonomy-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ncbi/openapi/ncbi-taxonomy-api-openapi.yml
- filename: ncbi-version-api-openapi.yml
  format: yaml
  label: National Center for Biotechnology Information (NCBI) Version API
  slug: ncbi-version-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ncbi/openapi/ncbi-version-api-openapi.yml
- filename: ncbi-virus-api-openapi.yml
  format: yaml
  label: National Center for Biotechnology Information (NCBI) Virus API
  slug: ncbi-virus-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ncbi/openapi/ncbi-virus-api-openapi.yml
- filename: ncbi-blast-api-openapi.yml
  format: yaml
  label: National Center for Biotechnology Information (NCBI) BLAST API
  slug: ncbi-blast-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ncbi/openapi/ncbi-blast-api-openapi.yml
- filename: ncbi-fetch-api-openapi.yml
  format: yaml
  label: National Center for Biotechnology Information (NCBI) Fetch API
  slug: ncbi-fetch-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ncbi/openapi/ncbi-fetch-api-openapi.yml
- filename: ncbi-info-api-openapi.yml
  format: yaml
  label: National Center for Biotechnology Information (NCBI) Info API
  slug: ncbi-info-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ncbi/openapi/ncbi-info-api-openapi.yml
- filename: ncbi-link-api-openapi.yml
  format: yaml
  label: National Center for Biotechnology Information (NCBI) Link API
  slug: ncbi-link-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ncbi/openapi/ncbi-link-api-openapi.yml
- filename: ncbi-search-api-openapi.yml
  format: yaml
  label: National Center for Biotechnology Information (NCBI) Search API
  slug: ncbi-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ncbi/openapi/ncbi-search-api-openapi.yml
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: conditional
    text: Users intending to send numerous queries and/or retrieve large numbers of records should comply with the following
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
    llms_txt_url: null
    x-probed: https://www.ncbi.nlm.nih.gov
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
name: National Center for Biotechnology Information (NCBI)
provenance_date: '2026-11-10'
provider_name: National Center for Biotechnology Information (NCBI)
provider_slug: ncbi
slug: ncbi-ai-preferences
source_date: '2026-11-10'
source_filename: ncbi-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.ncbi.nlm.nih.gov/home/about/policies/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: National Center for Biotechnology Information (NCBI)\naid: ncbi\nurl: https://www.ncbi.nlm.nih.gov/home/about/policies/\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: conditional\n  text: Users intending to send numerous queries and/or retrieve large numbers of records should comply with the\n    following\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n\
  \  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://www.ncbi.nlm.nih.gov\n"
source_yaml_url: https://artifacts.apis.io/ncbi/ai-preferences/ncbi-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from National Center for Biotechnology Information (NCBI)'s own page on 2026-11-10.
synthetic: false
tags:
- Bioinformatics
- Genomics
- Life Sciences
- PubMed
- Sequences
- BLAST
- Taxonomy
- Chemistry
- Open Access
- Research Data
- OAI-PMH
---
