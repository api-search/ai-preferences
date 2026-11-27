---
api_specs:
- filename: affectiva-annotations-api-openapi.yml
  format: yaml
  label: Affectiva Annotations API
  slug: affectiva-annotations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/affectiva/openapi/affectiva-annotations-api-openapi.yml
- filename: affectiva-data-collection-projects-api-openapi.yml
  format: yaml
  label: Affectiva data collection projects API
  slug: affectiva-data-collection-projects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/affectiva/openapi/affectiva-data-collection-projects-api-openapi.yml
- filename: affectiva-entries-api-openapi.yml
  format: yaml
  label: Affectiva Entries API
  slug: affectiva-entries-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/affectiva/openapi/affectiva-entries-api-openapi.yml
- filename: affectiva-event-configs-api-openapi.yml
  format: yaml
  label: Affectiva event configs API
  slug: affectiva-event-configs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/affectiva/openapi/affectiva-event-configs-api-openapi.yml
- filename: affectiva-event-instances-api-openapi.yml
  format: yaml
  label: Affectiva event instances API
  slug: affectiva-event-instances-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/affectiva/openapi/affectiva-event-instances-api-openapi.yml
- filename: affectiva-frame-sampling-jobs-api-openapi.yml
  format: yaml
  label: Affectiva frame sampling jobs API
  slug: affectiva-frame-sampling-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/affectiva/openapi/affectiva-frame-sampling-jobs-api-openapi.yml
- filename: affectiva-jobs-api-openapi.yml
  format: yaml
  label: Affectiva Jobs API
  slug: affectiva-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/affectiva/openapi/affectiva-jobs-api-openapi.yml
- filename: affectiva-labeling-job-annotations-api-openapi.yml
  format: yaml
  label: Affectiva Labeling Job Annotations API
  slug: affectiva-labeling-job-annotations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/affectiva/openapi/affectiva-labeling-job-annotations-api-openapi.yml
- filename: affectiva-labeling-jobs-api-openapi.yml
  format: yaml
  label: Affectiva Labeling Jobs API
  slug: affectiva-labeling-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/affectiva/openapi/affectiva-labeling-jobs-api-openapi.yml
- filename: affectiva-labeling-tasks-api-openapi.yml
  format: yaml
  label: Affectiva Labeling Tasks API
  slug: affectiva-labeling-tasks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/affectiva/openapi/affectiva-labeling-tasks-api-openapi.yml
- filename: affectiva-representation-storages-api-openapi.yml
  format: yaml
  label: Affectiva representation storages API
  slug: affectiva-representation-storages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/affectiva/openapi/affectiva-representation-storages-api-openapi.yml
- filename: affectiva-representations-api-openapi.yml
  format: yaml
  label: Affectiva Representations API
  slug: affectiva-representations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/affectiva/openapi/affectiva-representations-api-openapi.yml
- filename: affectiva-video-frames-api-openapi.yml
  format: yaml
  label: Affectiva Video Frames API
  slug: affectiva-video-frames-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/affectiva/openapi/affectiva-video-frames-api-openapi.yml
- filename: affectiva-video-segments-api-openapi.yml
  format: yaml
  label: Affectiva Video Segments API
  slug: affectiva-video-segments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/affectiva/openapi/affectiva-video-segments-api-openapi.yml
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: You shall not engage in any activity or use the Products in any manner that could damage, disable, overburden, impair or otherwise interfere with or disrupt the Products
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
    x-probed: https://www.affectiva.com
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
name: Affectiva
provenance_date: '2026-11-09'
provider_name: Affectiva
provider_slug: affectiva
slug: affectiva-ai-preferences
source_date: '2026-11-09'
source_filename: affectiva-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.affectiva.com/terms-of-service/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Affectiva\naid: affectiva\nurl: https://www.affectiva.com/terms-of-service/\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: You shall not engage in any activity or use the Products in any manner that could damage, disable, overburden,\n    impair or otherwise interfere with or disrupt the Products\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals:\
  \ false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://www.affectiva.com\n"
source_yaml_url: https://artifacts.apis.io/affectiva/ai-preferences/affectiva-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from Affectiva's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Emotion AI
- Artificial Intelligence
- Machine Learning
- Computer Vision
- Facial Coding
- Facial Expression Analysis
- Media Analytics
- Market Research
- Automotive
- Driver Monitoring
- Video Analysis
---
