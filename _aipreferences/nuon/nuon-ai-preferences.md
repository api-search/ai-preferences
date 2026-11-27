---
api_specs:
- filename: nuon-accounts-api-openapi.yml
  format: yaml
  label: Nuon Accounts API
  slug: nuon-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nuon/openapi/nuon-accounts-api-openapi.yml
- filename: nuon-actions-api-openapi.yml
  format: yaml
  label: Nuon Actions API
  slug: nuon-actions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nuon/openapi/nuon-actions-api-openapi.yml
- filename: nuon-actions-runner-api-openapi.yml
  format: yaml
  label: Nuon Actions/runner API
  slug: nuon-actions-runner-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nuon/openapi/nuon-actions-runner-api-openapi.yml
- filename: nuon-apps-api-openapi.yml
  format: yaml
  label: Nuon Apps API
  slug: nuon-apps-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nuon/openapi/nuon-apps-api-openapi.yml
- filename: nuon-auth-api-openapi.yml
  format: yaml
  label: Nuon Auth API
  slug: nuon-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nuon/openapi/nuon-auth-api-openapi.yml
- filename: nuon-components-api-openapi.yml
  format: yaml
  label: Nuon Components API
  slug: nuon-components-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nuon/openapi/nuon-components-api-openapi.yml
- filename: nuon-general-api-openapi.yml
  format: yaml
  label: Nuon General API
  slug: nuon-general-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nuon/openapi/nuon-general-api-openapi.yml
- filename: nuon-installs-api-openapi.yml
  format: yaml
  label: Nuon Installs API
  slug: nuon-installs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nuon/openapi/nuon-installs-api-openapi.yml
- filename: nuon-notebooks-api-openapi.yml
  format: yaml
  label: Nuon Notebooks API
  slug: nuon-notebooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nuon/openapi/nuon-notebooks-api-openapi.yml
- filename: nuon-onboarding-api-openapi.yml
  format: yaml
  label: Nuon Onboarding API
  slug: nuon-onboarding-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nuon/openapi/nuon-onboarding-api-openapi.yml
- filename: nuon-orgs-api-openapi.yml
  format: yaml
  label: Nuon Orgs API
  slug: nuon-orgs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nuon/openapi/nuon-orgs-api-openapi.yml
- filename: nuon-policy-reports-api-openapi.yml
  format: yaml
  label: Nuon Policy Reports API
  slug: nuon-policy-reports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nuon/openapi/nuon-policy-reports-api-openapi.yml
- filename: nuon-queues-api-openapi.yml
  format: yaml
  label: Nuon Queues API
  slug: nuon-queues-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nuon/openapi/nuon-queues-api-openapi.yml
- filename: nuon-runbooks-api-openapi.yml
  format: yaml
  label: Nuon Runbooks API
  slug: nuon-runbooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nuon/openapi/nuon-runbooks-api-openapi.yml
- filename: nuon-runners-api-openapi.yml
  format: yaml
  label: Nuon Runners API
  slug: nuon-runners-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nuon/openapi/nuon-runners-api-openapi.yml
- filename: nuon-runners-runner-api-openapi.yml
  format: yaml
  label: Nuon Runners/runner API
  slug: nuon-runners-runner-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nuon/openapi/nuon-runners-runner-api-openapi.yml
- filename: nuon-slack-api-openapi.yml
  format: yaml
  label: Nuon Slack API
  slug: nuon-slack-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nuon/openapi/nuon-slack-api-openapi.yml
- filename: nuon-vcs-api-openapi.yml
  format: yaml
  label: Nuon VCS API
  slug: nuon-vcs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nuon/openapi/nuon-vcs-api-openapi.yml
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: you shall not use any manual or automated software, devices or other processes (including but not limited to spiders, robots, scrapers, crawlers, avatars, data mining tools or the like) to "scrape" or download data from any web pages contained in the Services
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
    llms_txt_url: https://nuon.co/llms.txt
    x-probed: https://nuon.co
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
name: Nuon
provenance_date: '2026-11-10'
provider_name: Nuon
provider_slug: nuon
slug: nuon-ai-preferences
source_date: '2026-11-10'
source_filename: nuon-ai-preferences.yml
source_heading: AI Preferences
source_page: https://nuon.co/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Nuon\naid: nuon\nurl: https://nuon.co/terms\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: you shall not use any manual or automated software, devices or other processes (including but not limited\n    to spiders, robots, scrapers, crawlers, avatars, data mining tools or the like) to \"scrape\" or download data\n    from any web pages contained in the Services\nagent_purchases:\n  stance: unstated\n\
  \  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://nuon.co/llms.txt\n  x-probed: https://nuon.co\n"
source_yaml_url: https://artifacts.apis.io/nuon/ai-preferences/nuon-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from Nuon's own page on 2026-11-10.
synthetic: false
tags:
- Company
- BYOC
- Deployment
- Continuous Delivery
- DevOps
- Infrastructure
- Cloud
- Multi-Cloud
- Kubernetes
- Terraform
- Platform Engineering
---
