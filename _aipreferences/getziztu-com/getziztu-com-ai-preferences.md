---
api_specs:
- filename: getziztu-com-characters-api-openapi.yml
  format: yaml
  label: getziztu-com Characters API
  slug: getziztu-com-characters-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getziztu-com/openapi/getziztu-com-characters-api-openapi.yml
- filename: getziztu-com-credits-api-openapi.yml
  format: yaml
  label: getziztu-com Credits API
  slug: getziztu-com-credits-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getziztu-com/openapi/getziztu-com-credits-api-openapi.yml
- filename: getziztu-com-director-api-openapi.yml
  format: yaml
  label: getziztu-com Director API
  slug: getziztu-com-director-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getziztu-com/openapi/getziztu-com-director-api-openapi.yml
- filename: getziztu-com-export-api-openapi.yml
  format: yaml
  label: getziztu-com Export API
  slug: getziztu-com-export-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getziztu-com/openapi/getziztu-com-export-api-openapi.yml
- filename: getziztu-com-generate-api-openapi.yml
  format: yaml
  label: getziztu-com Generate API
  slug: getziztu-com-generate-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getziztu-com/openapi/getziztu-com-generate-api-openapi.yml
- filename: getziztu-com-jobs-api-openapi.yml
  format: yaml
  label: getziztu-com Jobs API
  slug: getziztu-com-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getziztu-com/openapi/getziztu-com-jobs-api-openapi.yml
- filename: getziztu-com-media-api-openapi.yml
  format: yaml
  label: getziztu-com Media API
  slug: getziztu-com-media-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getziztu-com/openapi/getziztu-com-media-api-openapi.yml
- filename: getziztu-com-meta-api-openapi.yml
  format: yaml
  label: getziztu-com Meta API
  slug: getziztu-com-meta-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getziztu-com/openapi/getziztu-com-meta-api-openapi.yml
- filename: getziztu-com-music-api-openapi.yml
  format: yaml
  label: getziztu-com Music API
  slug: getziztu-com-music-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getziztu-com/openapi/getziztu-com-music-api-openapi.yml
- filename: getziztu-com-places-api-openapi.yml
  format: yaml
  label: getziztu-com Places API
  slug: getziztu-com-places-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getziztu-com/openapi/getziztu-com-places-api-openapi.yml
- filename: getziztu-com-projects-api-openapi.yml
  format: yaml
  label: getziztu-com Projects API
  slug: getziztu-com-projects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getziztu-com/openapi/getziztu-com-projects-api-openapi.yml
- filename: getziztu-com-script-api-openapi.yml
  format: yaml
  label: getziztu-com Script API
  slug: getziztu-com-script-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getziztu-com/openapi/getziztu-com-script-api-openapi.yml
- filename: getziztu-com-shots-api-openapi.yml
  format: yaml
  label: getziztu-com Shots API
  slug: getziztu-com-shots-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getziztu-com/openapi/getziztu-com-shots-api-openapi.yml
- filename: getziztu-com-tools-api-openapi.yml
  format: yaml
  label: getziztu-com Tools API
  slug: getziztu-com-tools-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getziztu-com/openapi/getziztu-com-tools-api-openapi.yml
claim_count: 3
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: Attack, overload, scrape or reverse engineer the service, get around its limits or resell access to it.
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
    llms_txt_url: https://getziztu.com/llms.txt
    x-probed: https://getziztu.com
  train_ai:
    stance: prohibited
    text: We do not use your content to train AI models.
  train_genai:
    stance: prohibited
    text: We do not use your content to train AI models.
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: getziztu-com
provenance_date: '2026-11-09'
provider_name: getziztu-com
provider_slug: getziztu-com
slug: getziztu-com-ai-preferences
source_date: '2026-11-09'
source_filename: getziztu-com-ai-preferences.yml
source_heading: AI Preferences
source_page: https://getziztu.com/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: getziztu-com\naid: getziztu-com\nurl: https://getziztu.com/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: We do not use your content to train AI models.\ntrain_genai:\n  stance: prohibited\n  text: We do not use your content to train AI models.\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: Attack, overload, scrape or reverse engineer the service, get around its limits or resell access to it.\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals:\
  \ false\n  ai_txt_url: null\n  llms_txt_url: https://getziztu.com/llms.txt\n  x-probed: https://getziztu.com\n"
source_yaml_url: https://artifacts.apis.io/getziztu-com/ai-preferences/getziztu-com-ai-preferences.yml
stated_fields:
- train_ai
- train_genai
- agent_actions
summary_line: 3 quoted statements, read from getziztu-com's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Artificial Intelligence
- Video
- Social Media
- Content Creation
---
