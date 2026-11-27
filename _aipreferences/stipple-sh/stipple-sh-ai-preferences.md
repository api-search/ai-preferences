---
api_specs:
- filename: stipple-sh-agent-card-json-api-openapi.yml
  format: yaml
  label: stipple-sh Agent Card.json API
  slug: stipple-sh-agent-card-json-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stipple-sh/openapi/stipple-sh-agent-card-json-api-openapi.yml
- filename: stipple-sh-agent-json-api-openapi.yml
  format: yaml
  label: stipple-sh Agent.json API
  slug: stipple-sh-agent-json-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stipple-sh/openapi/stipple-sh-agent-json-api-openapi.yml
- filename: stipple-sh-agents-md-api-openapi.yml
  format: yaml
  label: stipple-sh Agents.md API
  slug: stipple-sh-agents-md-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stipple-sh/openapi/stipple-sh-agents-md-api-openapi.yml
- filename: stipple-sh-auth-api-openapi.yml
  format: yaml
  label: stipple-sh Auth API
  slug: stipple-sh-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stipple-sh/openapi/stipple-sh-auth-api-openapi.yml
- filename: stipple-sh-bids-api-openapi.yml
  format: yaml
  label: stipple-sh Bids API
  slug: stipple-sh-bids-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stipple-sh/openapi/stipple-sh-bids-api-openapi.yml
- filename: stipple-sh-companies-api-openapi.yml
  format: yaml
  label: stipple-sh Companies API
  slug: stipple-sh-companies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stipple-sh/openapi/stipple-sh-companies-api-openapi.yml
- filename: stipple-sh-health-api-openapi.yml
  format: yaml
  label: stipple-sh Health API
  slug: stipple-sh-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stipple-sh/openapi/stipple-sh-health-api-openapi.yml
- filename: stipple-sh-healthz-api-openapi.yml
  format: yaml
  label: stipple-sh Healthz API
  slug: stipple-sh-healthz-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stipple-sh/openapi/stipple-sh-healthz-api-openapi.yml
- filename: stipple-sh-keys-usage-api-openapi.yml
  format: yaml
  label: stipple-sh Keys & usage API
  slug: stipple-sh-keys-usage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stipple-sh/openapi/stipple-sh-keys-usage-api-openapi.yml
- filename: stipple-sh-livez-api-openapi.yml
  format: yaml
  label: stipple-sh Livez API
  slug: stipple-sh-livez-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stipple-sh/openapi/stipple-sh-livez-api-openapi.yml
- filename: stipple-sh-llms-txt-api-openapi.yml
  format: yaml
  label: stipple-sh Llms.txt API
  slug: stipple-sh-llms-txt-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stipple-sh/openapi/stipple-sh-llms-txt-api-openapi.yml
- filename: stipple-sh-meta-api-openapi.yml
  format: yaml
  label: stipple-sh Meta API
  slug: stipple-sh-meta-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stipple-sh/openapi/stipple-sh-meta-api-openapi.yml
- filename: stipple-sh-orgs-api-openapi.yml
  format: yaml
  label: stipple-sh Orgs API
  slug: stipple-sh-orgs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stipple-sh/openapi/stipple-sh-orgs-api-openapi.yml
- filename: stipple-sh-tenders-api-openapi.yml
  format: yaml
  label: stipple-sh Tenders API
  slug: stipple-sh-tenders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stipple-sh/openapi/stipple-sh-tenders-api-openapi.yml
- filename: stipple-sh-well-known-api-openapi.yml
  format: yaml
  label: stipple-sh .well Known API
  slug: stipple-sh-well-known-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stipple-sh/openapi/stipple-sh-well-known-api-openapi.yml
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: unstated
    text: null
  agent_onboarding:
    stance: prohibited
    text: get around limits, quotas or payment, including by rotating identities or automating key creation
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
    llms_txt_url: https://www.stipple.sh/llms.txt
    x-probed: https://stipple.sh
  train_ai:
    stance: prohibited
    text: We do not use your bid documents or company documents to train models.
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: stipple-sh
provenance_date: '2026-11-10'
provider_name: stipple-sh
provider_slug: stipple-sh
slug: stipple-sh-ai-preferences
source_date: '2026-11-10'
source_filename: stipple-sh-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.stipple.sh/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: stipple-sh\naid: stipple-sh\nurl: https://www.stipple.sh/terms\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: We do not use your bid documents or company documents to train models.\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: prohibited\n  text: get around limits, quotas or payment, including by rotating identities or automating key creation\nagent_actions:\n  stance: unstated\n  text: null\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: true\n  ai_txt_url:\
  \ null\n  llms_txt_url: https://www.stipple.sh/llms.txt\n  x-probed: https://stipple.sh\n"
source_yaml_url: https://artifacts.apis.io/stipple-sh/ai-preferences/stipple-sh-ai-preferences.yml
stated_fields:
- train_ai
- agent_onboarding
summary_line: 2 quoted statements, read from stipple-sh's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Government
- Procurement
- Tenders
- Australia
- Grants
---
