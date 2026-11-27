---
api_specs:
- filename: oxen-ai-api-openapi.yml
  format: yaml
  label: Oxen Ai API
  slug: oxen-ai-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/oxen/openapi/oxen-ai-api-openapi.yml
- filename: oxen-branches-api-openapi.yml
  format: yaml
  label: Oxen Branches API
  slug: oxen-branches-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/oxen/openapi/oxen-branches-api-openapi.yml
- filename: oxen-commits-api-openapi.yml
  format: yaml
  label: Oxen Commits API
  slug: oxen-commits-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/oxen/openapi/oxen-commits-api-openapi.yml
- filename: oxen-compare-api-openapi.yml
  format: yaml
  label: Oxen Compare API
  slug: oxen-compare-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/oxen/openapi/oxen-compare-api-openapi.yml
- filename: oxen-data-frames-api-openapi.yml
  format: yaml
  label: Oxen Data Frames API
  slug: oxen-data-frames-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/oxen/openapi/oxen-data-frames-api-openapi.yml
- filename: oxen-directories-api-openapi.yml
  format: yaml
  label: Oxen Directories API
  slug: oxen-directories-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/oxen/openapi/oxen-directories-api-openapi.yml
- filename: oxen-evaluations-api-openapi.yml
  format: yaml
  label: Oxen Evaluations API
  slug: oxen-evaluations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/oxen/openapi/oxen-evaluations-api-openapi.yml
- filename: oxen-export-api-openapi.yml
  format: yaml
  label: Oxen Export API
  slug: oxen-export-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/oxen/openapi/oxen-export-api-openapi.yml
- filename: oxen-files-api-openapi.yml
  format: yaml
  label: Oxen Files API
  slug: oxen-files-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/oxen/openapi/oxen-files-api-openapi.yml
- filename: oxen-fine-tunes-api-openapi.yml
  format: yaml
  label: Oxen Fine Tunes API
  slug: oxen-fine-tunes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/oxen/openapi/oxen-fine-tunes-api-openapi.yml
- filename: oxen-health-api-openapi.yml
  format: yaml
  label: Oxen Health API
  slug: oxen-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/oxen/openapi/oxen-health-api-openapi.yml
- filename: oxen-import-api-openapi.yml
  format: yaml
  label: Oxen Import API
  slug: oxen-import-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/oxen/openapi/oxen-import-api-openapi.yml
- filename: oxen-merge-api-openapi.yml
  format: yaml
  label: Oxen Merge API
  slug: oxen-merge-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/oxen/openapi/oxen-merge-api-openapi.yml
- filename: oxen-metadata-api-openapi.yml
  format: yaml
  label: Oxen Metadata API
  slug: oxen-metadata-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/oxen/openapi/oxen-metadata-api-openapi.yml
- filename: oxen-namespaces-api-openapi.yml
  format: yaml
  label: Oxen Namespaces API
  slug: oxen-namespaces-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/oxen/openapi/oxen-namespaces-api-openapi.yml
- filename: oxen-repositories-api-openapi.yml
  format: yaml
  label: Oxen Repositories API
  slug: oxen-repositories-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/oxen/openapi/oxen-repositories-api-openapi.yml
- filename: oxen-version-files-api-openapi.yml
  format: yaml
  label: Oxen Version Files API
  slug: oxen-version-files-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/oxen/openapi/oxen-version-files-api-openapi.yml
- filename: oxen-workspace-files-api-openapi.yml
  format: yaml
  label: Oxen Workspace Files API
  slug: oxen-workspace-files-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/oxen/openapi/oxen-workspace-files-api-openapi.yml
- filename: oxen-workspaces-api-openapi.yml
  format: yaml
  label: Oxen Workspaces API
  slug: oxen-workspaces-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/oxen/openapi/oxen-workspaces-api-openapi.yml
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
    llms_txt_url: https://www.oxen.ai/llms.txt
    x-probed: https://www.oxen.ai
  train_ai:
    stance: prohibited
    text: Oxen shall only process Your Data as necessary to perform its obligations under these Terms. For avoidance of doubt, this excludes the Data from analytics and model training.
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Oxen
provenance_date: '2026-11-10'
provider_name: Oxen
provider_slug: oxen
slug: oxen-ai-preferences
source_date: '2026-11-10'
source_filename: oxen-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.oxen.ai/legal/evaluation-terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Oxen\naid: oxen\nurl: https://www.oxen.ai/legal/evaluation-terms\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: Oxen shall only process Your Data as necessary to perform its obligations under these Terms. For avoidance\n    of doubt, this excludes the Data from analytics and model training.\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: unstated\n  text: null\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals:\
  \ false\n  ai_txt_url: null\n  llms_txt_url: https://www.oxen.ai/llms.txt\n  x-probed: https://www.oxen.ai\n"
source_yaml_url: https://artifacts.apis.io/oxen/ai-preferences/oxen-ai-preferences.yml
stated_fields:
- train_ai
summary_line: 1 quoted statement, read from Oxen's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Data Version Control
- Machine Learning
- Artificial Intelligence
- Fine-Tuning
- Inference
- Datasets
- MLOps
- LLM
- Model Deployment
- Developer Tools
- Version Control
---
