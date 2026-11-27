---
api_specs:
- filename: findadoctor-si-about-api-openapi.yml
  format: yaml
  label: findadoctor-si About API
  slug: findadoctor-si-about-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/findadoctor-si/openapi/findadoctor-si-about-api-openapi.yml
- filename: findadoctor-si-doctors-api-openapi.yml
  format: yaml
  label: findadoctor-si Doctors API
  slug: findadoctor-si-doctors-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/findadoctor-si/openapi/findadoctor-si-doctors-api-openapi.yml
- filename: findadoctor-si-gp-practices-api-openapi.yml
  format: yaml
  label: findadoctor-si Gp Practices API
  slug: findadoctor-si-gp-practices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/findadoctor-si/openapi/findadoctor-si-gp-practices-api-openapi.yml
- filename: findadoctor-si-procedure-volumes-api-openapi.yml
  format: yaml
  label: findadoctor-si Procedure Volumes API
  slug: findadoctor-si-procedure-volumes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/findadoctor-si/openapi/findadoctor-si-procedure-volumes-api-openapi.yml
- filename: findadoctor-si-procedures-api-openapi.yml
  format: yaml
  label: findadoctor-si Procedures API
  slug: findadoctor-si-procedures-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/findadoctor-si/openapi/findadoctor-si-procedures-api-openapi.yml
- filename: findadoctor-si-search-api-openapi.yml
  format: yaml
  label: findadoctor-si Search API
  slug: findadoctor-si-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/findadoctor-si/openapi/findadoctor-si-search-api-openapi.yml
- filename: findadoctor-si-specialties-api-openapi.yml
  format: yaml
  label: findadoctor-si Specialties API
  slug: findadoctor-si-specialties-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/findadoctor-si/openapi/findadoctor-si-specialties-api-openapi.yml
- filename: findadoctor-si-terms-api-openapi.yml
  format: yaml
  label: findadoctor-si Terms API
  slug: findadoctor-si-terms-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/findadoctor-si/openapi/findadoctor-si-terms-api-openapi.yml
- filename: findadoctor-si-waitlist-api-openapi.yml
  format: yaml
  label: findadoctor-si Waitlist API
  slug: findadoctor-si-waitlist-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/findadoctor-si/openapi/findadoctor-si-waitlist-api-openapi.yml
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: conditional
    text: We may limit or block requests that do.
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: allowed
    text: for use by AI agents and the people they act for
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: true
    llms_txt_url: https://findadoctor.si/llms.txt
    x-probed: https://findadoctor.si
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
name: findadoctor-si
provenance_date: '2026-11-09'
provider_name: findadoctor-si
provider_slug: findadoctor-si
slug: findadoctor-si-ai-preferences
source_date: '2026-11-09'
source_filename: findadoctor-si-ai-preferences.yml
source_heading: AI Preferences
source_page: https://findadoctor.si/terms/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: findadoctor-si\naid: findadoctor-si\nurl: https://findadoctor.si/terms/\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: allowed\n  text: for use by AI agents and the people they act for\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: conditional\n  text: We may limit or block requests that do.\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: true\n  ai_txt_url: null\n  llms_txt_url: https://findadoctor.si/llms.txt\n  x-probed: https://findadoctor.si\n"
source_yaml_url: https://artifacts.apis.io/findadoctor-si/ai-preferences/findadoctor-si-ai-preferences.yml
stated_fields:
- ai_use
- agent_actions
summary_line: 2 quoted statements, read from findadoctor-si's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Healthcare
- Data
- Artificial Intelligence
- Doctor
- International
---
