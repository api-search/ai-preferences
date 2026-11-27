---
api_specs:
- filename: semrush-hermes-partner-api-api-openapi.yml
  format: yaml
  label: Semrush Hermes Partner API
  slug: semrush-hermes-partner-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/semrush/openapi/semrush-hermes-partner-api-api-openapi.yml
- filename: semrush-jwt-issuer-api-openapi.yml
  format: yaml
  label: Semrush JWT Issuer API
  slug: semrush-jwt-issuer-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/semrush/openapi/semrush-jwt-issuer-api-openapi.yml
- filename: semrush-partner-service-api-openapi.yml
  format: yaml
  label: Semrush Partner Service API
  slug: semrush-partner-service-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/semrush/openapi/semrush-partner-service-api-openapi.yml
claim_count: 3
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
    stance: prohibited
    text: use, access, copy, or process any Semrush intellectual property (including insights, analyses, suggestions, graphs and other outputs from the Services, including generative AI outputs) or Semrush Confidential Information as inputs/prompts into
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: https://www.semrush.com/llms.txt
    x-probed: https://www.semrush.com
  train_ai:
    stance: prohibited
    text: use, access, copy, or process any Semrush intellectual property (including insights, analyses, suggestions, graphs and other outputs from the Services, including generative AI outputs) or Semrush Confidential Information as inputs/prompts into, or for the purposes of developing, training
  train_genai:
    stance: prohibited
    text: any artificial intelligence, machine learning, or similar technologies (including but not limited to large language models, generative AI systems, predictive analytics, or algorithmic models)
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Semrush
provenance_date: '2026-11-10'
provider_name: Semrush
provider_slug: semrush
slug: semrush-ai-preferences
source_date: '2026-11-10'
source_filename: semrush-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.semrush.com/company/legal/terms-of-service/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Semrush\naid: semrush\nurl: https://www.semrush.com/company/legal/terms-of-service/\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\n  truncated: true\ntrain_ai:\n  stance: prohibited\n  text: use, access, copy, or process any Semrush intellectual property (including insights, analyses, suggestions,\n    graphs and other outputs from the Services, including generative AI outputs) or Semrush Confidential Information\n    as inputs/prompts into, or for the purposes of developing, training\ntrain_genai:\n  stance: prohibited\n  text: any artificial intelligence, machine learning, or similar technologies (including but not limited\
  \ to large\n    language models, generative AI systems, predictive analytics, or algorithmic models)\nai_use:\n  stance: prohibited\n  text: use, access, copy, or process any Semrush intellectual property (including insights, analyses, suggestions,\n    graphs and other outputs from the Services, including generative AI outputs) or Semrush Confidential Information\n    as inputs/prompts into\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: unstated\n  text: null\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://www.semrush.com/llms.txt\n  x-probed: https://www.semrush.com\n"
source_yaml_url: https://artifacts.apis.io/semrush/ai-preferences/semrush-ai-preferences.yml
stated_fields:
- train_ai
- train_genai
- ai_use
summary_line: 3 quoted statements, read from Semrush's own page on 2026-11-10.
synthetic: false
tags:
- Data
- Search Engines
- SEO
- Marketing
- Marketing Intelligence
- Content Marketing
- Advertising
- Competitive Intelligence
- Keyword Research
- Backlinks
- Rank Tracking
- AI Search Visibility
- Local SEO
- MCP
---
