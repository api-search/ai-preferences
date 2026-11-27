---
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: to access or scrape the Site by any automated means unless you are a search engine crawling the Site for the sole purpose of creating a publicly accessible search index
  agent_onboarding:
    stance: prohibited
    text: to create an account for the purpose of making a competitive assessment of our services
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
    x-probed: https://katefarms.com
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
name: Kate Farms
provenance_date: '2026-11-09'
provider_name: Kate Farms
provider_slug: kate-farms
slug: kate-farms-ai-preferences
source_date: '2026-11-09'
source_filename: kate-farms-ai-preferences.yml
source_heading: AI Preferences
source_page: https://shop.katefarms.com/policies/terms-of-service
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Kate Farms\naid: kate-farms\nurl: https://shop.katefarms.com/policies/terms-of-service\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\n  sources:\n  - https://katefarms.com/policy/terms-of-use/\n  - https://shop.katefarms.com/policies/terms-of-service\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: prohibited\n  text: to create an account for the purpose of making a competitive assessment of our services\nagent_actions:\n  stance: prohibited\n  text: to access or scrape the Site by any automated means unless you\
  \ are a search engine crawling the Site for\n    the sole purpose of creating a publicly accessible search index\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://katefarms.com\n"
source_yaml_url: https://artifacts.apis.io/kate-farms/ai-preferences/kate-farms-ai-preferences.yml
stated_fields:
- agent_onboarding
- agent_actions
summary_line: 2 quoted statements, read from Kate Farms's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Nutrition
- Medical Nutrition
- Health
- Food and Beverage
- Consumer Packaged Goods
- E-Commerce
- Agentic Commerce
- Retail
- Shopify
- GraphQL
---
