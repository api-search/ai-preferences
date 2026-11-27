---
api_specs:
- filename: docker-config-api-openapi.yml
  format: yaml
  label: Docker Config API
  slug: docker-config-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/docker/openapi/docker-config-api-openapi.yml
- filename: docker-container-api-openapi.yml
  format: yaml
  label: Docker Container API
  slug: docker-container-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/docker/openapi/docker-container-api-openapi.yml
- filename: docker-distribution-api-openapi.yml
  format: yaml
  label: Docker Distribution API
  slug: docker-distribution-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/docker/openapi/docker-distribution-api-openapi.yml
- filename: docker-exec-api-openapi.yml
  format: yaml
  label: Docker Exec API
  slug: docker-exec-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/docker/openapi/docker-exec-api-openapi.yml
- filename: docker-image-api-openapi.yml
  format: yaml
  label: Docker Image API
  slug: docker-image-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/docker/openapi/docker-image-api-openapi.yml
- filename: docker-network-api-openapi.yml
  format: yaml
  label: Docker Network API
  slug: docker-network-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/docker/openapi/docker-network-api-openapi.yml
- filename: docker-node-api-openapi.yml
  format: yaml
  label: Docker Node API
  slug: docker-node-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/docker/openapi/docker-node-api-openapi.yml
- filename: docker-plugin-api-openapi.yml
  format: yaml
  label: Docker Plugin API
  slug: docker-plugin-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/docker/openapi/docker-plugin-api-openapi.yml
- filename: docker-secret-api-openapi.yml
  format: yaml
  label: Docker Secret API
  slug: docker-secret-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/docker/openapi/docker-secret-api-openapi.yml
- filename: docker-service-api-openapi.yml
  format: yaml
  label: Docker Service API
  slug: docker-service-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/docker/openapi/docker-service-api-openapi.yml
- filename: docker-session-api-openapi.yml
  format: yaml
  label: Docker Session API
  slug: docker-session-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/docker/openapi/docker-session-api-openapi.yml
- filename: docker-swarm-api-openapi.yml
  format: yaml
  label: Docker Swarm API
  slug: docker-swarm-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/docker/openapi/docker-swarm-api-openapi.yml
- filename: docker-system-api-openapi.yml
  format: yaml
  label: Docker System API
  slug: docker-system-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/docker/openapi/docker-system-api-openapi.yml
- filename: docker-task-api-openapi.yml
  format: yaml
  label: Docker Task API
  slug: docker-task-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/docker/openapi/docker-task-api-openapi.yml
- filename: docker-volume-api-openapi.yml
  format: yaml
  label: Docker Volume API
  slug: docker-volume-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/docker/openapi/docker-volume-api-openapi.yml
claim_count: 3
description: ''
doc:
  agent_actions:
    stance: conditional
    text: Use automated means (agents, robots, spiders, scrapers, or similar) to access the Website or Services except as permitted by Docker (for example, through documented APIs and within published limits).
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: conditional
    text: You will comply with the acceptable use policy from each applicable provider, as made available by Docker to you.
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: null
    x-probed: https://www.docker.com
  train_ai:
    stance: conditional
    text: Train competing artificial intelligence or machine learning models without our express written consent, as further described below.
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Docker
provenance_date: '2026-11-09'
provider_name: Docker
provider_slug: docker
slug: docker-ai-preferences
source_date: '2026-11-09'
source_filename: docker-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.docker.com/legal/docker-terms-use/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Docker\naid: docker\nurl: https://www.docker.com/legal/docker-terms-use/\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: conditional\n  text: Train competing artificial intelligence or machine learning models without our express written consent,\n    as further described below.\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: conditional\n  text: You will comply with the acceptable use policy from each applicable provider, as made available by Docker\n    to you.\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: conditional\n  text: Use automated means (agents,\
  \ robots, spiders, scrapers, or similar) to access the Website or Services except\n    as permitted by Docker (for example, through documented APIs and within published limits).\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://www.docker.com\n"
source_yaml_url: https://artifacts.apis.io/docker/ai-preferences/docker-ai-preferences.yml
stated_fields:
- train_ai
- ai_use
- agent_actions
summary_line: 3 quoted statements, read from Docker's own page on 2026-11-09.
synthetic: false
tags:
- Cloud
- Containers
- Developer Tools
- DevOps
- Infrastructure
- Microservices
- Docker
---
