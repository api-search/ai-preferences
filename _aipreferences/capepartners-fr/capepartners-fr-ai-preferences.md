---
api_specs:
- filename: capepartners-fr-activity-api-openapi.yml
  format: yaml
  label: Cape Partners Activity API
  slug: capepartners-fr-activity-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/capepartners-fr/openapi/capepartners-fr-activity-api-openapi.yml
- filename: capepartners-fr-confidentiality-api-openapi.yml
  format: yaml
  label: Cape Partners Confidentiality API
  slug: capepartners-fr-confidentiality-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/capepartners-fr/openapi/capepartners-fr-confidentiality-api-openapi.yml
- filename: capepartners-fr-dataquality-api-openapi.yml
  format: yaml
  label: Cape Partners Data Quality API
  slug: capepartners-fr-dataquality-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/capepartners-fr/openapi/capepartners-fr-dataquality-api-openapi.yml
- filename: capepartners-fr-dealflow-api-openapi.yml
  format: yaml
  label: Cape Partners Deal Flow API
  slug: capepartners-fr-dealflow-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/capepartners-fr/openapi/capepartners-fr-dealflow-api-openapi.yml
- filename: capepartners-fr-discovery-api-openapi.yml
  format: yaml
  label: Cape Partners Discovery API
  slug: capepartners-fr-discovery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/capepartners-fr/openapi/capepartners-fr-discovery-api-openapi.yml
- filename: capepartners-fr-exchange-api-openapi.yml
  format: yaml
  label: Cape Partners Exchange API
  slug: capepartners-fr-exchange-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/capepartners-fr/openapi/capepartners-fr-exchange-api-openapi.yml
- filename: capepartners-fr-identity-api-openapi.yml
  format: yaml
  label: Cape Partners Identity API
  slug: capepartners-fr-identity-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/capepartners-fr/openapi/capepartners-fr-identity-api-openapi.yml
- filename: capepartners-fr-infomemos-api-openapi.yml
  format: yaml
  label: Cape Partners Info Memos API
  slug: capepartners-fr-infomemos-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/capepartners-fr/openapi/capepartners-fr-infomemos-api-openapi.yml
- filename: capepartners-fr-interest-api-openapi.yml
  format: yaml
  label: Cape Partners Interest API
  slug: capepartners-fr-interest-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/capepartners-fr/openapi/capepartners-fr-interest-api-openapi.yml
- filename: capepartners-fr-mandate-api-openapi.yml
  format: yaml
  label: Cape Partners Mandate API
  slug: capepartners-fr-mandate-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/capepartners-fr/openapi/capepartners-fr-mandate-api-openapi.yml
- filename: capepartners-fr-matching-api-openapi.yml
  format: yaml
  label: Cape Partners Matching API
  slug: capepartners-fr-matching-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/capepartners-fr/openapi/capepartners-fr-matching-api-openapi.yml
- filename: capepartners-fr-pairings-api-openapi.yml
  format: yaml
  label: Cape Partners Pairings API
  slug: capepartners-fr-pairings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/capepartners-fr/openapi/capepartners-fr-pairings-api-openapi.yml
- filename: capepartners-fr-registration-api-openapi.yml
  format: yaml
  label: Cape Partners Registration API
  slug: capepartners-fr-registration-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/capepartners-fr/openapi/capepartners-fr-registration-api-openapi.yml
- filename: capepartners-fr-search-api-openapi.yml
  format: yaml
  label: Cape Partners Search API
  slug: capepartners-fr-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/capepartners-fr/openapi/capepartners-fr-search-api-openapi.yml
- filename: capepartners-fr-valuation-api-openapi.yml
  format: yaml
  label: Cape Partners Valuation API
  slug: capepartners-fr-valuation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/capepartners-fr/openapi/capepartners-fr-valuation-api-openapi.yml
- filename: capepartners-fr-documents-api-openapi.yml
  format: yaml
  label: Cape Partners Documents API
  slug: capepartners-fr-documents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/capepartners-fr/openapi/capepartners-fr-documents-api-openapi.yml
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: You shall not reverse-engineer, scrape, de-anonymise, or circumvent the masking, gating, or 403-access controls of the Platform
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
    content_signals: true
    llms_txt_url: https://www.capepartners.fr/llms.txt
    x-probed: https://www.capepartners.fr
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
name: Cape Partners
provenance_date: '2026-11-09'
provider_name: Cape Partners
provider_slug: capepartners-fr
slug: capepartners-fr-ai-preferences
source_date: '2026-11-09'
source_filename: capepartners-fr-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.capepartners.fr/tos
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Cape Partners\naid: capepartners-fr\nurl: https://www.capepartners.fr/tos\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: You shall not reverse-engineer, scrape, de-anonymise, or circumvent the masking, gating, or 403-access controls\n    of the Platform\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: true\n  ai_txt_url: null\n  llms_txt_url:\
  \ https://www.capepartners.fr/llms.txt\n  x-probed: https://www.capepartners.fr\n"
source_yaml_url: https://artifacts.apis.io/capepartners-fr/ai-preferences/capepartners-fr-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from Cape Partners's own page on 2026-11-09.
synthetic: false
tags:
- Mergers and Acquisitions
- Deal Flow
- Valuation
- Investment
- Financial Services
- Agents
- A2A
- France
- Technology
- Software-as-a-Service
---
