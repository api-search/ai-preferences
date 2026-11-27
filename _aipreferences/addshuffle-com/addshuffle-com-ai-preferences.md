---
api_specs:
- filename: addshuffle-com-credits-api-openapi.yml
  format: yaml
  label: Shuffle Credits API
  slug: addshuffle-com-credits-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/addshuffle-com/openapi/addshuffle-com-credits-api-openapi.yml
- filename: addshuffle-com-l402-api-openapi.yml
  format: yaml
  label: Shuffle L402 API
  slug: addshuffle-com-l402-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/addshuffle-com/openapi/addshuffle-com-l402-api-openapi.yml
- filename: addshuffle-com-manual-mode-api-openapi.yml
  format: yaml
  label: Shuffle Manual Mode API
  slug: addshuffle-com-manual-mode-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/addshuffle-com/openapi/addshuffle-com-manual-mode-api-openapi.yml
- filename: addshuffle-com-utilities-api-openapi.yml
  format: yaml
  label: Shuffle Utilities API
  slug: addshuffle-com-utilities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/addshuffle-com/openapi/addshuffle-com-utilities-api-openapi.yml
- filename: addshuffle-com-video-chain-api-openapi.yml
  format: yaml
  label: Shuffle Video Chain API
  slug: addshuffle-com-video-chain-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/addshuffle-com/openapi/addshuffle-com-video-chain-api-openapi.yml
claim_count: 4
description: ''
doc:
  agent_actions:
    stance: conditional
    text: Use automated means (bots, scrapers, spiders) to access the Service except as permitted by robots.txt for public pages
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: allowed
    text: When the Service buys or pays for something at your request, that transaction is between you and the merchant or provider
  ai_use:
    stance: allowed
    text: The Service is built on third-party models and infrastructure.
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: https://www.textshuffle.com/llms.txt
    x-probed: https://www.textshuffle.com
  train_ai:
    stance: conditional
    text: Your content may be used to train AI models.
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Shuffle
provenance_date: '2026-11-09'
provider_name: Shuffle
provider_slug: addshuffle-com
slug: addshuffle-com-ai-preferences
source_date: '2026-11-09'
source_filename: addshuffle-com-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.textshuffle.com/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Shuffle\naid: addshuffle-com\nurl: https://www.textshuffle.com/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: conditional\n  text: Your content may be used to train AI models.\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: allowed\n  text: The Service is built on third-party models and infrastructure.\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: conditional\n  text: Use automated means (bots, scrapers, spiders) to access the Service except as permitted by robots.txt for\n    public pages\nagent_purchases:\n  stance: allowed\n  text: When the Service\
  \ buys or pays for something at your request, that transaction is between you and the merchant\n    or provider\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://www.textshuffle.com/llms.txt\n  x-probed: https://www.textshuffle.com\n"
source_yaml_url: https://artifacts.apis.io/addshuffle-com/ai-preferences/addshuffle-com-ai-preferences.yml
stated_fields:
- train_ai
- ai_use
- agent_actions
- agent_purchases
summary_line: 4 quoted statements, read from Shuffle's own page on 2026-11-09.
synthetic: false
tags:
- Artificial Intelligence
- Social Media
- Automation
- Marketing
- Software-as-a-Service
---
