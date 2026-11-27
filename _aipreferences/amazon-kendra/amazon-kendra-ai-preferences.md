---
api_specs:
- filename: amazon-kendra-data-sources-api-openapi.yml
  format: yaml
  label: Amazon Kendra Data Sources API
  slug: amazon-kendra-data-sources-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-kendra/openapi/amazon-kendra-data-sources-api-openapi.yml
- filename: amazon-kendra-documents-api-openapi.yml
  format: yaml
  label: Amazon Kendra Documents API
  slug: amazon-kendra-documents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-kendra/openapi/amazon-kendra-documents-api-openapi.yml
- filename: amazon-kendra-experience-api-openapi.yml
  format: yaml
  label: Amazon Kendra Experience API
  slug: amazon-kendra-experience-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-kendra/openapi/amazon-kendra-experience-api-openapi.yml
- filename: amazon-kendra-indexes-api-openapi.yml
  format: yaml
  label: Amazon Kendra Indexes API
  slug: amazon-kendra-indexes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-kendra/openapi/amazon-kendra-indexes-api-openapi.yml
- filename: amazon-kendra-queries-api-openapi.yml
  format: yaml
  label: Amazon Kendra Queries API
  slug: amazon-kendra-queries-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-kendra/openapi/amazon-kendra-queries-api-openapi.yml
- filename: amazon-kendra-query-suggestions-api-openapi.yml
  format: yaml
  label: Amazon Kendra Query Suggestions API
  slug: amazon-kendra-query-suggestions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-kendra/openapi/amazon-kendra-query-suggestions-api-openapi.yml
- filename: amazon-kendra-thesaurus-api-openapi.yml
  format: yaml
  label: Amazon Kendra Thesaurus API
  slug: amazon-kendra-thesaurus-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-kendra/openapi/amazon-kendra-thesaurus-api-openapi.yml
- filename: amazon-kendra-faqs-api-openapi.yml
  format: yaml
  label: Amazon Kendra FA Qs API
  slug: amazon-kendra-faqs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-kendra/openapi/amazon-kendra-faqs-api-openapi.yml
- filename: amazon-kendra-access-control-configuration-api-openapi.yml
  format: yaml
  label: Amazon Kendra Kendra Access Control Configuration API
  slug: amazon-kendra-access-control-configuration-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-kendra/openapi/amazon-kendra-access-control-configuration-api-openapi.yml
- filename: amazon-kendra-data-source-sync-job-api-openapi.yml
  format: yaml
  label: Amazon Kendra Kendra Data Source Sync Job API
  slug: amazon-kendra-data-source-sync-job-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-kendra/openapi/amazon-kendra-data-source-sync-job-api-openapi.yml
- filename: amazon-kendra-featured-results-set-api-openapi.yml
  format: yaml
  label: Amazon Kendra Kendra Featured Results Set API
  slug: amazon-kendra-featured-results-set-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-kendra/openapi/amazon-kendra-featured-results-set-api-openapi.yml
- filename: amazon-kendra-operations-api-openapi.yml
  format: yaml
  label: Amazon Kendra Kendra Operations API
  slug: amazon-kendra-operations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-kendra/openapi/amazon-kendra-operations-api-openapi.yml
- filename: amazon-kendra-principal-mapping-api-openapi.yml
  format: yaml
  label: Amazon Kendra Kendra Principal Mapping API
  slug: amazon-kendra-principal-mapping-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-kendra/openapi/amazon-kendra-principal-mapping-api-openapi.yml
- filename: amazon-kendra-query-suggestions-block-list-api-openapi.yml
  format: yaml
  label: Amazon Kendra Kendra Query Suggestions Block List API
  slug: amazon-kendra-query-suggestions-block-list-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-kendra/openapi/amazon-kendra-query-suggestions-block-list-api-openapi.yml
- filename: amazon-kendra-rescore-execution-plan-api-openapi.yml
  format: yaml
  label: Amazon Kendra Kendra Rescore Execution Plan API
  slug: amazon-kendra-rescore-execution-plan-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-kendra/openapi/amazon-kendra-rescore-execution-plan-api-openapi.yml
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
    text: You may instruct AWS not to use and store your Amazon CloudWatch ML Content as described in the prior sentence by configuring an AI services opt-out policy using AWS Organizations.
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Amazon Kendra
provenance_date: '2026-11-09'
provider_name: Amazon Kendra
provider_slug: amazon-kendra
slug: amazon-kendra-ai-preferences
source_date: '2026-11-09'
source_filename: amazon-kendra-ai-preferences.yml
source_heading: AI Preferences
source_page: https://aws.amazon.com/service-terms/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Amazon Kendra\naid: amazon-kendra\nurl: https://aws.amazon.com/service-terms/\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\n  truncated: true\ntrain_ai:\n  stance: conditional\n  text: You may instruct AWS not to use and store your Amazon CloudWatch ML Content as described in the prior sentence\n    by configuring an AI services opt-out policy using AWS Organizations.\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: unstated\n  text: null\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header:\
  \ false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://aws.amazon.com\n"
source_yaml_url: https://artifacts.apis.io/amazon-kendra/ai-preferences/amazon-kendra-ai-preferences.yml
stated_fields:
- train_ai
summary_line: 1 quoted statement, read from Amazon Kendra's own page on 2026-11-09.
synthetic: false
tags:
- Artificial Intelligence
- Amazon Web Services
- Enterprise Search
- Knowledge Management
- Machine Learning
- Natural-Language
- Search
---
