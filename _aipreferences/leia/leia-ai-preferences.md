---
api_specs:
- filename: leia-media-transformation-api-openapi.yml
  format: yaml
  label: Leia Media Transformation API
  slug: leia-media-transformation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/leia/openapi/leia-media-transformation-api-openapi.yml
- filename: leia-product-pricing-api-openapi.yml
  format: yaml
  label: Leia Product Pricing API
  slug: leia-product-pricing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/leia/openapi/leia-product-pricing-api-openapi.yml
- filename: leia-protocol-api-openapi.yml
  format: yaml
  label: Leia Protocol API
  slug: leia-protocol-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/leia/openapi/leia-protocol-api-openapi.yml
- filename: leia-storage-api-openapi.yml
  format: yaml
  label: Leia Storage API
  slug: leia-storage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/leia/openapi/leia-storage-api-openapi.yml
claim_count: 3
description: ''
doc:
  agent_actions:
    stance: conditional
    text: efforts to interfere with the Service or engage with the Service in unauthorized ways (for example, automated ways)
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: allowed
    text: The Services use an artificial intelligence ("AI") tool to generate Your Content.
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: https://www.leiainc.com/llms.txt
    x-probed: https://immersity.ai
  train_ai:
    stance: conditional
    text: to use Your Content for training, research or academic purposes where Leia including, but not limited to, redistributing, publishing, causing the publication of anonymized copies or Your Content in research or academic papers
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Leia
provenance_date: '2026-11-09'
provider_name: Leia
provider_slug: leia
slug: leia-ai-preferences
source_date: '2026-11-09'
source_filename: leia-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.leiainc.com/terms-conditions
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Leia\naid: leia\nurl: https://www.leiainc.com/terms-conditions\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: conditional\n  text: to use Your Content for training, research or academic purposes where Leia including, but not limited to,\n    redistributing, publishing, causing the publication of anonymized copies or Your Content in research or academic\n    papers\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: allowed\n  text: The Services use an artificial intelligence (\"AI\") tool to generate Your Content.\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance:\
  \ conditional\n  text: efforts to interfere with the Service or engage with the Service in unauthorized ways (for example, automated\n    ways)\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://www.leiainc.com/llms.txt\n  x-probed: https://immersity.ai\n"
source_yaml_url: https://artifacts.apis.io/leia/ai-preferences/leia-ai-preferences.yml
stated_fields:
- train_ai
- ai_use
- agent_actions
summary_line: 3 quoted statements, read from Leia's own page on 2026-11-09.
synthetic: false
tags:
- 3D
- Spatial Computing
- Computer Vision
- depth-estimation
- Image Processing
- Video Processing
- Generative AI
- Displays
- Media Transformation
- Immersive Experiences
---
