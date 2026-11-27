---
api_specs:
- filename: backworkhealth-com-agent-tools-api-openapi.yml
  format: yaml
  label: Backwork Agent Tools API
  slug: backworkhealth-com-agent-tools-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/backworkhealth-com/openapi/backworkhealth-com-agent-tools-api-openapi.yml
- filename: backworkhealth-com-certified-releases-api-openapi.yml
  format: yaml
  label: Backwork Certified Releases API
  slug: backworkhealth-com-certified-releases-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/backworkhealth-com/openapi/backworkhealth-com-certified-releases-api-openapi.yml
- filename: backworkhealth-com-claims-api-openapi.yml
  format: yaml
  label: Backwork Claims API
  slug: backworkhealth-com-claims-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/backworkhealth-com/openapi/backworkhealth-com-claims-api-openapi.yml
- filename: backworkhealth-com-codes-api-openapi.yml
  format: yaml
  label: Backwork Codes API
  slug: backworkhealth-com-codes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/backworkhealth-com/openapi/backworkhealth-com-codes-api-openapi.yml
- filename: backworkhealth-com-compliance-api-openapi.yml
  format: yaml
  label: Backwork Compliance API
  slug: backworkhealth-com-compliance-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/backworkhealth-com/openapi/backworkhealth-com-compliance-api-openapi.yml
- filename: backworkhealth-com-coverage-api-openapi.yml
  format: yaml
  label: Backwork Coverage API
  slug: backworkhealth-com-coverage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/backworkhealth-com/openapi/backworkhealth-com-coverage-api-openapi.yml
- filename: backworkhealth-com-drugs-api-openapi.yml
  format: yaml
  label: Backwork Drugs API
  slug: backworkhealth-com-drugs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/backworkhealth-com/openapi/backworkhealth-com-drugs-api-openapi.yml
- filename: backworkhealth-com-health-api-openapi.yml
  format: yaml
  label: Backwork Health API
  slug: backworkhealth-com-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/backworkhealth-com/openapi/backworkhealth-com-health-api-openapi.yml
- filename: backworkhealth-com-policies-api-openapi.yml
  format: yaml
  label: Backwork Policies API
  slug: backworkhealth-com-policies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/backworkhealth-com/openapi/backworkhealth-com-policies-api-openapi.yml
- filename: backworkhealth-com-prior-auth-api-openapi.yml
  format: yaml
  label: Backwork Prior Auth API
  slug: backworkhealth-com-prior-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/backworkhealth-com/openapi/backworkhealth-com-prior-auth-api-openapi.yml
- filename: backworkhealth-com-reference-api-openapi.yml
  format: yaml
  label: Backwork Reference API
  slug: backworkhealth-com-reference-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/backworkhealth-com/openapi/backworkhealth-com-reference-api-openapi.yml
- filename: backworkhealth-com-spending-api-openapi.yml
  format: yaml
  label: Backwork Spending API
  slug: backworkhealth-com-spending-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/backworkhealth-com/openapi/backworkhealth-com-spending-api-openapi.yml
- filename: backworkhealth-com-webhooks-api-openapi.yml
  format: yaml
  label: Backwork Webhooks API
  slug: backworkhealth-com-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/backworkhealth-com/openapi/backworkhealth-com-webhooks-api-openapi.yml
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: Scrape, crawl, or use automated means to access the Service beyond what is permitted by our API or robots.txt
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
    llms_txt_url: https://backworkhealth.com/llms.txt
    x-probed: https://backworkhealth.com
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
name: Backwork
provenance_date: '2026-11-09'
provider_name: Backwork
provider_slug: backworkhealth-com
slug: backworkhealth-com-ai-preferences
source_date: '2026-11-09'
source_filename: backworkhealth-com-ai-preferences.yml
source_heading: AI Preferences
source_page: https://backworkhealth.com/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Backwork\naid: backworkhealth-com\nurl: https://backworkhealth.com/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: Scrape, crawl, or use automated means to access the Service beyond what is permitted by our API or robots.txt\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://backworkhealth.com/llms.txt\n\
  \  x-probed: https://backworkhealth.com\n"
source_yaml_url: https://artifacts.apis.io/backworkhealth-com/ai-preferences/backworkhealth-com-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from Backwork's own page on 2026-11-09.
synthetic: false
tags:
- Healthcare
- Insurance
- Policy
- Medicare
- Compliance
---
