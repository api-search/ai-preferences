---
api_specs:
- filename: mon-ami-care-plans-api-openapi.yml
  format: yaml
  label: Mon Ami Care Plans API
  slug: mon-ami-care-plans-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mon-ami/openapi/mon-ami-care-plans-api-openapi.yml
- filename: mon-ami-client-calls-api-openapi.yml
  format: yaml
  label: Mon Ami Client Calls API
  slug: mon-ami-client-calls-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mon-ami/openapi/mon-ami-client-calls-api-openapi.yml
- filename: mon-ami-clients-api-openapi.yml
  format: yaml
  label: Mon Ami Clients API
  slug: mon-ami-clients-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mon-ami/openapi/mon-ami-clients-api-openapi.yml
- filename: mon-ami-copays-api-openapi.yml
  format: yaml
  label: Mon Ami Copays API
  slug: mon-ami-copays-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mon-ami/openapi/mon-ami-copays-api-openapi.yml
- filename: mon-ami-documents-api-openapi.yml
  format: yaml
  label: Mon Ami Documents API
  slug: mon-ami-documents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mon-ami/openapi/mon-ami-documents-api-openapi.yml
- filename: mon-ami-funding-sources-api-openapi.yml
  format: yaml
  label: Mon Ami Funding Sources API
  slug: mon-ami-funding-sources-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mon-ami/openapi/mon-ami-funding-sources-api-openapi.yml
- filename: mon-ami-languages-api-openapi.yml
  format: yaml
  label: Mon Ami Languages API
  slug: mon-ami-languages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mon-ami/openapi/mon-ami-languages-api-openapi.yml
- filename: mon-ami-people-api-openapi.yml
  format: yaml
  label: Mon Ami People API
  slug: mon-ami-people-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mon-ami/openapi/mon-ami-people-api-openapi.yml
- filename: mon-ami-programs-api-openapi.yml
  format: yaml
  label: Mon Ami Programs API
  slug: mon-ami-programs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mon-ami/openapi/mon-ami-programs-api-openapi.yml
- filename: mon-ami-provider-referrals-api-openapi.yml
  format: yaml
  label: Mon Ami Provider Referrals API
  slug: mon-ami-provider-referrals-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mon-ami/openapi/mon-ami-provider-referrals-api-openapi.yml
- filename: mon-ami-providers-api-openapi.yml
  format: yaml
  label: Mon Ami Providers API
  slug: mon-ami-providers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mon-ami/openapi/mon-ami-providers-api-openapi.yml
- filename: mon-ami-services-api-openapi.yml
  format: yaml
  label: Mon Ami Services API
  slug: mon-ami-services-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mon-ami/openapi/mon-ami-services-api-openapi.yml
- filename: mon-ami-sites-api-openapi.yml
  format: yaml
  label: Mon Ami Sites API
  slug: mon-ami-sites-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mon-ami/openapi/mon-ami-sites-api-openapi.yml
- filename: mon-ami-tasks-api-openapi.yml
  format: yaml
  label: Mon Ami Tasks API
  slug: mon-ami-tasks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mon-ami/openapi/mon-ami-tasks-api-openapi.yml
- filename: mon-ami-visits-api-openapi.yml
  format: yaml
  label: Mon Ami Visits API
  slug: mon-ami-visits-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mon-ami/openapi/mon-ami-visits-api-openapi.yml
- filename: mon-ami-volunteers-api-openapi.yml
  format: yaml
  label: Mon Ami Volunteers API
  slug: mon-ami-volunteers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mon-ami/openapi/mon-ami-volunteers-api-openapi.yml
- filename: mon-ami-webhooks-api-openapi.yml
  format: yaml
  label: Mon Ami Webhooks API
  slug: mon-ami-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mon-ami/openapi/mon-ami-webhooks-api-openapi.yml
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: use software or automated agents or scripts to produce multiple accounts on the Site, or to generate automated searches, requests, or queries to (or to strip, scrape, or mine data from) the Site
  agent_onboarding:
    stance: prohibited
    text: use software or automated agents or scripts to produce multiple accounts on the Site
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
    x-probed: https://www.monami.io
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
name: Mon Ami
provenance_date: '2026-11-10'
provider_name: Mon Ami
provider_slug: mon-ami
slug: mon-ami-ai-preferences
source_date: '2026-11-10'
source_filename: mon-ami-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.monami.io/terms-of-use/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Mon Ami\naid: mon-ami\nurl: https://www.monami.io/terms-of-use/\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: prohibited\n  text: use software or automated agents or scripts to produce multiple accounts on the Site\nagent_actions:\n  stance: prohibited\n  text: use software or automated agents or scripts to produce multiple accounts on the Site, or to generate automated\n    searches, requests, or queries to (or to strip, scrape, or mine data from) the Site\nagent_purchases:\n\
  \  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://www.monami.io\n"
source_yaml_url: https://artifacts.apis.io/mon-ami/ai-preferences/mon-ami-ai-preferences.yml
stated_fields:
- agent_onboarding
- agent_actions
summary_line: 2 quoted statements, read from Mon Ami's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Healthcare
- Aging Services
- Disability Services
- Case Management
- Care Coordination
- FHIR
- HIPAA
---
