---
api_specs:
- filename: liquid-death-discovery-api-openapi.yml
  format: yaml
  label: Liquid Death Discovery API
  slug: liquid-death-discovery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/liquid-death/openapi/liquid-death-discovery-api-openapi.yml
claim_count: 3
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: You may not use any automated means, including but not limited to robots, spiders, crawlers, scrapers, data mining tools, or any other automated software or device, to access, scrape, harvest, collect, or index any portion of the Site
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: prohibited
    text: using buying agents or conducting fraudulent activities on the Services is prohibited.
  ai_use:
    stance: unstated
    text: null
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: https://liquiddeath.com/llms.txt
    x-probed: https://liquiddeath.com
  train_ai:
    stance: unstated
    text: null
  train_genai:
    stance: prohibited
    text: to train, develop, improve, or otherwise inform any machine learning model, artificial intelligence system, large language model, generative AI application, or any similar technology
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Liquid Death
provenance_date: '2026-11-09'
provider_name: Liquid Death
provider_slug: liquid-death
slug: liquid-death-ai-preferences
source_date: '2026-11-09'
source_filename: liquid-death-ai-preferences.yml
source_heading: AI Preferences
source_page: https://liquiddeath.com/policies/terms-of-service
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Liquid Death\naid: liquid-death\nurl: https://liquiddeath.com/policies/terms-of-service\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\n  truncated: true\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: prohibited\n  text: to train, develop, improve, or otherwise inform any machine learning model, artificial intelligence system,\n    large language model, generative AI application, or any similar technology\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: You may not use any automated means, including but not limited\
  \ to robots, spiders, crawlers, scrapers, data\n    mining tools, or any other automated software or device, to access, scrape, harvest, collect, or index any portion\n    of the Site\nagent_purchases:\n  stance: prohibited\n  text: using buying agents or conducting fraudulent activities on the Services is prohibited.\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://liquiddeath.com/llms.txt\n  x-probed: https://liquiddeath.com\n"
source_yaml_url: https://artifacts.apis.io/liquid-death/ai-preferences/liquid-death-ai-preferences.yml
stated_fields:
- train_genai
- agent_actions
- agent_purchases
summary_line: 3 quoted statements, read from Liquid Death's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Beverages
- Consumer Packaged Goods
- Direct to Consumer
- E-Commerce
- Retail
- Agentic Commerce
- Universal Commerce Protocol
- MCP
- Shopify
---
