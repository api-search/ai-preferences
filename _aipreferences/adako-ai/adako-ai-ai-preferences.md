---
api_specs:
- filename: adako-ai-adako-api-openapi.yml
  format: yaml
  label: Adako Adako API
  slug: adako-ai-adako-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/adako-ai/openapi/adako-ai-adako-api-openapi.yml
- filename: adako-ai-chatgpt-ads-api-openapi.yml
  format: yaml
  label: Adako ChatGPT Ads API
  slug: adako-ai-chatgpt-ads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/adako-ai/openapi/adako-ai-chatgpt-ads-api-openapi.yml
- filename: adako-ai-discovery-api-openapi.yml
  format: yaml
  label: Adako Discovery API
  slug: adako-ai-discovery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/adako-ai/openapi/adako-ai-discovery-api-openapi.yml
- filename: adako-ai-google-ads-api-openapi.yml
  format: yaml
  label: Adako Google Ads API
  slug: adako-ai-google-ads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/adako-ai/openapi/adako-ai-google-ads-api-openapi.yml
- filename: adako-ai-linkedin-ads-api-openapi.yml
  format: yaml
  label: Adako LinkedIn Ads API
  slug: adako-ai-linkedin-ads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/adako-ai/openapi/adako-ai-linkedin-ads-api-openapi.yml
- filename: adako-ai-meta-ads-api-openapi.yml
  format: yaml
  label: Adako Meta Ads API
  slug: adako-ai-meta-ads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/adako-ai/openapi/adako-ai-meta-ads-api-openapi.yml
- filename: adako-ai-tiktok-ads-api-openapi.yml
  format: yaml
  label: Adako TikTok Ads API
  slug: adako-ai-tiktok-ads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/adako-ai/openapi/adako-ai-tiktok-ads-api-openapi.yml
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: conditional
    text: overload or disrupt the Service, including with automated traffic beyond normal tool use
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
    llms_txt_url: https://adako.ai/llms.txt
    x-probed: https://adako.ai
  train_ai:
    stance: prohibited
    text: extract platform data in breach of a platform’s terms, or use it to build datasets for training AI models
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Adako
provenance_date: '2026-11-09'
provider_name: Adako
provider_slug: adako-ai
slug: adako-ai-ai-preferences
source_date: '2026-11-09'
source_filename: adako-ai-ai-preferences.yml
source_heading: AI Preferences
source_page: https://adako.ai/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Adako\naid: adako-ai\nurl: https://adako.ai/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: extract platform data in breach of a platform’s terms, or use it to build datasets for training AI models\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: conditional\n  text: overload or disrupt the Service, including with automated traffic beyond normal tool use\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n\
  \  ai_txt_url: null\n  llms_txt_url: https://adako.ai/llms.txt\n  x-probed: https://adako.ai\n"
source_yaml_url: https://artifacts.apis.io/adako-ai/ai-preferences/adako-ai-ai-preferences.yml
stated_fields:
- train_ai
- agent_actions
summary_line: 2 quoted statements, read from Adako's own page on 2026-11-09.
synthetic: false
tags:
- Advertising
- Artificial Intelligence
- Marketing
- MCP
- Automation
---
