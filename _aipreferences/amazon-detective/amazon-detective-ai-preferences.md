---
api_specs:
- filename: amazon-detective-graph-api-openapi.yml
  format: yaml
  label: Amazon Detective Graph API
  slug: amazon-detective-graph-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-detective/openapi/amazon-detective-graph-api-openapi.yml
- filename: amazon-detective-investigations-api-openapi.yml
  format: yaml
  label: Amazon Detective Investigations API
  slug: amazon-detective-investigations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-detective/openapi/amazon-detective-investigations-api-openapi.yml
- filename: amazon-detective-invitations-api-openapi.yml
  format: yaml
  label: Amazon Detective Invitations API
  slug: amazon-detective-invitations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-detective/openapi/amazon-detective-invitations-api-openapi.yml
- filename: amazon-detective-members-api-openapi.yml
  format: yaml
  label: Amazon Detective Members API
  slug: amazon-detective-members-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-detective/openapi/amazon-detective-members-api-openapi.yml
- filename: amazon-detective-organizations-api-openapi.yml
  format: yaml
  label: Amazon Detective Organizations API
  slug: amazon-detective-organizations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-detective/openapi/amazon-detective-organizations-api-openapi.yml
- filename: amazon-detective-tags-api-openapi.yml
  format: yaml
  label: Amazon Detective Tags API
  slug: amazon-detective-tags-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-detective/openapi/amazon-detective-tags-api-openapi.yml
- filename: amazon-detective-data-sources-api-openapi.yml
  format: yaml
  label: Amazon Detective Data Sources API
  slug: amazon-detective-data-sources-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-detective/openapi/amazon-detective-data-sources-api-openapi.yml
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
    stance: unstated
    text: null
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: null
    x-probed: https://aws.amazon.com
  train_ai:
    stance: conditional
    text: we may use and store your Amazon CloudWatch ML Content to develop and improve that functionality and its underlying technologies
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Amazon Detective
provenance_date: '2026-11-09'
provider_name: Amazon Detective
provider_slug: amazon-detective
slug: amazon-detective-ai-preferences
source_date: '2026-11-09'
source_filename: amazon-detective-ai-preferences.yml
source_heading: AI Preferences
source_page: https://aws.amazon.com/service-terms/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Amazon Detective\naid: amazon-detective\nurl: https://aws.amazon.com/service-terms/\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\n  truncated: true\ntrain_ai:\n  stance: conditional\n  text: we may use and store your Amazon CloudWatch ML Content to develop and improve that functionality and its\n    underlying technologies\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: unstated\n  text: null\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n\
  \  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://aws.amazon.com\n"
source_yaml_url: https://artifacts.apis.io/amazon-detective/ai-preferences/amazon-detective-ai-preferences.yml
stated_fields:
- train_ai
summary_line: 1 quoted statement, read from Amazon Detective's own page on 2026-11-09.
synthetic: false
tags:
- Amazon Web Services
- Forensics
- Investigations
- Security
---
