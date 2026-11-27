---
api_specs:
- filename: kreatorflow-ai-audio-api-openapi.yml
  format: yaml
  label: kreatorflow-ai Audio API
  slug: kreatorflow-ai-audio-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kreatorflow-ai/openapi/kreatorflow-ai-audio-api-openapi.yml
- filename: kreatorflow-ai-images-api-openapi.yml
  format: yaml
  label: kreatorflow-ai Images API
  slug: kreatorflow-ai-images-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kreatorflow-ai/openapi/kreatorflow-ai-images-api-openapi.yml
- filename: kreatorflow-ai-jobs-api-openapi.yml
  format: yaml
  label: kreatorflow-ai Jobs API
  slug: kreatorflow-ai-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kreatorflow-ai/openapi/kreatorflow-ai-jobs-api-openapi.yml
- filename: kreatorflow-ai-lip-sync-api-openapi.yml
  format: yaml
  label: kreatorflow-ai Lip Sync API
  slug: kreatorflow-ai-lip-sync-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kreatorflow-ai/openapi/kreatorflow-ai-lip-sync-api-openapi.yml
- filename: kreatorflow-ai-mcp-api-openapi.yml
  format: yaml
  label: kreatorflow-ai MCP API
  slug: kreatorflow-ai-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kreatorflow-ai/openapi/kreatorflow-ai-mcp-api-openapi.yml
- filename: kreatorflow-ai-models-api-openapi.yml
  format: yaml
  label: kreatorflow-ai Models API
  slug: kreatorflow-ai-models-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kreatorflow-ai/openapi/kreatorflow-ai-models-api-openapi.yml
- filename: kreatorflow-ai-uploads-api-openapi.yml
  format: yaml
  label: kreatorflow-ai Uploads API
  slug: kreatorflow-ai-uploads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kreatorflow-ai/openapi/kreatorflow-ai-uploads-api-openapi.yml
- filename: kreatorflow-ai-video-api-openapi.yml
  format: yaml
  label: kreatorflow-ai Video API
  slug: kreatorflow-ai-video-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kreatorflow-ai/openapi/kreatorflow-ai-video-api-openapi.yml
claim_count: 3
description: ''
doc:
  agent_actions:
    stance: conditional
    text: The assistant acts on your instructions. Anything it does in your account while you have authorised it counts as done by you, and you are responsible for it.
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
    llms_txt_url: https://kreatorflow.ai/llms.txt
    x-probed: https://kreatorflow.ai
  train_ai:
    stance: conditional
    text: We do not use your private prompts, uploads or generated outputs to train AI models without your explicit opt-in consent.
  train_genai:
    stance: conditional
    text: We do not use your private prompts, uploads or generated outputs to train AI models without your explicit opt-in consent.
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: kreatorflow-ai
provenance_date: '2026-11-09'
provider_name: kreatorflow-ai
provider_slug: kreatorflow-ai
slug: kreatorflow-ai-ai-preferences
source_date: '2026-11-09'
source_filename: kreatorflow-ai-ai-preferences.yml
source_heading: AI Preferences
source_page: https://kreatorflow.ai/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: kreatorflow-ai\naid: kreatorflow-ai\nurl: https://kreatorflow.ai/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: conditional\n  text: We do not use your private prompts, uploads or generated outputs to train AI models without your explicit\n    opt-in consent.\ntrain_genai:\n  stance: conditional\n  text: We do not use your private prompts, uploads or generated outputs to train AI models without your explicit\n    opt-in consent.\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: conditional\n  text: The assistant acts on your instructions.\
  \ Anything it does in your account while you have authorised it counts\n    as done by you, and you are responsible for it.\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://kreatorflow.ai/llms.txt\n  x-probed: https://kreatorflow.ai\n"
source_yaml_url: https://artifacts.apis.io/kreatorflow-ai/ai-preferences/kreatorflow-ai-ai-preferences.yml
stated_fields:
- train_ai
- train_genai
- agent_actions
summary_line: 3 quoted statements, read from kreatorflow-ai's own page on 2026-11-09.
synthetic: false
tags:
- Artificial Intelligence
- Video
- Image
- Voice
- Platform
---
