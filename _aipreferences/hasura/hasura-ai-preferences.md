---
api_specs:
- filename: hasura-asyncapi.yml
  format: yaml
  label: Hasura GraphQL API
  slug: hasura-graphql-api
  spec_type: AsyncAPI
  url: https://artifacts.apis.io/hasura/asyncapi/hasura-asyncapi.yml
- filename: hasura-healthz-api-openapi.yml
  format: yaml
  label: Hasura Healthz API
  slug: hasura-healthz-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hasura/openapi/hasura-healthz-api-openapi.yml
- filename: hasura-metadata-api-openapi.yml
  format: yaml
  label: Hasura Metadata API
  slug: hasura-metadata-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hasura/openapi/hasura-metadata-api-openapi.yml
- filename: hasura-query-api-openapi.yml
  format: yaml
  label: Hasura Query API
  slug: hasura-query-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hasura/openapi/hasura-query-api-openapi.yml
- filename: hasura-source-health-api-openapi.yml
  format: yaml
  label: Hasura Source Health API
  slug: hasura-source-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hasura/openapi/hasura-source-health-api-openapi.yml
- filename: hasura-v1alpha1-api-openapi.yml
  format: yaml
  label: Hasura V1alpha1 API
  slug: hasura-v1alpha1-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hasura/openapi/hasura-v1alpha1-api-openapi.yml
- filename: hasura-v1beta1-api-openapi.yml
  format: yaml
  label: Hasura V1beta1 API
  slug: hasura-v1beta1-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hasura/openapi/hasura-v1beta1-api-openapi.yml
- filename: hasura-version-api-openapi.yml
  format: yaml
  label: Hasura Version API
  slug: hasura-version-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hasura/openapi/hasura-version-api-openapi.yml
- filename: hasura-graph-ql-api-openapi.yml
  format: yaml
  label: Hasura Graph QL API
  slug: hasura-graph-ql-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hasura/openapi/hasura-graph-ql-api-openapi.yml
claim_count: 3
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: Use Hasura Cloud Platform/Services in a manner that (A) circumvents applicable usage limits or pricing mechanisms, (B) generates excessive automated requests or workloads that are not consistent with normal use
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
    x-probed: https://hasura.io
  train_ai:
    stance: conditional
    text: Except as expressly authorized by the User, Hasura shall not use User Materials to train, fine tune, or improve any general purpose artificial intelligence or machine learning models.
  train_genai:
    stance: conditional
    text: Except as expressly authorized by the User, Hasura shall not use User Materials to train, fine tune, or improve any general purpose artificial intelligence or machine learning models.
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Hasura
provenance_date: '2026-11-09'
provider_name: Hasura
provider_slug: hasura
slug: hasura-ai-preferences
source_date: '2026-11-09'
source_filename: hasura-ai-preferences.yml
source_heading: AI Preferences
source_page: https://hasura.io/legal/hasura-cloud-terms-of-service
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Hasura\naid: hasura\nurl: https://hasura.io/legal/hasura-cloud-terms-of-service\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: conditional\n  text: Except as expressly authorized by the User, Hasura shall not use User Materials to train, fine tune, or\n    improve any general purpose artificial intelligence or machine learning models.\ntrain_genai:\n  stance: conditional\n  text: Except as expressly authorized by the User, Hasura shall not use User Materials to train, fine tune, or\n    improve any general purpose artificial intelligence or machine learning models.\nai_use:\n  stance: unstated\n  text: null\n\
  agent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: Use Hasura Cloud Platform/Services in a manner that (A) circumvents applicable usage limits or pricing mechanisms,\n    (B) generates excessive automated requests or workloads that are not consistent with normal use\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://hasura.io\n"
source_yaml_url: https://artifacts.apis.io/hasura/ai-preferences/hasura-ai-preferences.yml
stated_fields:
- train_ai
- train_genai
- agent_actions
summary_line: 3 quoted statements, read from Hasura's own page on 2026-11-09.
synthetic: false
tags:
- Data Access
- GraphQL
- Real-Time
---
