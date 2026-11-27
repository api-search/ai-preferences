---
api_specs:
- filename: amazon-codeartifact-domain-api-openapi.yml
  format: yaml
  label: Amazon CodeArtifact Domain API
  slug: amazon-codeartifact-domain-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-codeartifact/openapi/amazon-codeartifact-domain-api-openapi.yml
- filename: amazon-codeartifact-domains-api-openapi.yml
  format: yaml
  label: Amazon CodeArtifact Domains API
  slug: amazon-codeartifact-domains-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-codeartifact/openapi/amazon-codeartifact-domains-api-openapi.yml
- filename: amazon-codeartifact-package-api-openapi.yml
  format: yaml
  label: Amazon CodeArtifact Package API
  slug: amazon-codeartifact-package-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-codeartifact/openapi/amazon-codeartifact-package-api-openapi.yml
- filename: amazon-codeartifact-repositories-api-openapi.yml
  format: yaml
  label: Amazon CodeArtifact Repositories API
  slug: amazon-codeartifact-repositories-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-codeartifact/openapi/amazon-codeartifact-repositories-api-openapi.yml
- filename: amazon-codeartifact-repository-api-openapi.yml
  format: yaml
  label: Amazon CodeArtifact Repository API
  slug: amazon-codeartifact-repository-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-codeartifact/openapi/amazon-codeartifact-repository-api-openapi.yml
- filename: amazon-codeartifact-authorization-token-api-openapi.yml
  format: yaml
  label: Amazon CodeArtifact Authorization Token API
  slug: amazon-codeartifact-authorization-token-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-codeartifact/openapi/amazon-codeartifact-authorization-token-api-openapi.yml
- filename: amazon-codeartifact-packages-api-openapi.yml
  format: yaml
  label: Amazon CodeArtifact Packages API
  slug: amazon-codeartifact-packages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-codeartifact/openapi/amazon-codeartifact-packages-api-openapi.yml
- filename: amazon-codeartifact-tag-api-openapi.yml
  format: yaml
  label: Amazon CodeArtifact Tag API
  slug: amazon-codeartifact-tag-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-codeartifact/openapi/amazon-codeartifact-tag-api-openapi.yml
- filename: amazon-codeartifact-tags-api-openapi.yml
  format: yaml
  label: Amazon CodeArtifact Tags API
  slug: amazon-codeartifact-tags-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-codeartifact/openapi/amazon-codeartifact-tags-api-openapi.yml
- filename: amazon-codeartifact-untag-api-openapi.yml
  format: yaml
  label: Amazon CodeArtifact Untag API
  slug: amazon-codeartifact-untag-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-codeartifact/openapi/amazon-codeartifact-untag-api-openapi.yml
- filename: amazon-codeartifact-operations-api-openapi.yml
  format: yaml
  label: Amazon CodeArtifact Codeartifact Operations API
  slug: amazon-codeartifact-operations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-codeartifact/openapi/amazon-codeartifact-operations-api-openapi.yml
- filename: amazon-codeartifact-package-group-api-openapi.yml
  format: yaml
  label: Amazon CodeArtifact Codeartifact Package Group API
  slug: amazon-codeartifact-package-group-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-codeartifact/openapi/amazon-codeartifact-package-group-api-openapi.yml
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
name: Amazon CodeArtifact
provenance_date: '2026-11-09'
provider_name: Amazon CodeArtifact
provider_slug: amazon-codeartifact
slug: amazon-codeartifact-ai-preferences
source_date: '2026-11-09'
source_filename: amazon-codeartifact-ai-preferences.yml
source_heading: AI Preferences
source_page: https://aws.amazon.com/service-terms/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Amazon CodeArtifact\naid: amazon-codeartifact\nurl: https://aws.amazon.com/service-terms/\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\n  truncated: true\ntrain_ai:\n  stance: conditional\n  text: You may instruct AWS not to use and store your Amazon CloudWatch ML Content as described in the prior sentence\n    by configuring an AI services opt-out policy using AWS Organizations.\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: unstated\n  text: null\nagent_purchases:\n  stance: unstated\n  text: null\n\
  signals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://aws.amazon.com\n"
source_yaml_url: https://artifacts.apis.io/amazon-codeartifact/ai-preferences/amazon-codeartifact-ai-preferences.yml
stated_fields:
- train_ai
summary_line: 1 quoted statement, read from Amazon CodeArtifact's own page on 2026-11-09.
synthetic: false
tags:
- Amazon
- Amazon Web Services
- Artifact Repository
- Package Management
- DevOps
- Software Supply Chain
- npm
- Maven
- PyPI
- NuGet
- Developer Tools
---
