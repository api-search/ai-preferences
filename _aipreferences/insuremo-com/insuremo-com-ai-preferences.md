---
api_specs:
- filename: insuremo-com-openapi-generated.yml
  format: yaml
  label: insureMO API Platform
  slug: insuremo-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/insuremo-com/openapi/_ae-authored/insuremo-com-openapi-generated.yml
claim_count: 3
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: scrape, crawl, index, harvest, mirror or extract any part of the insureMO Site or its content using automated means such as bots, scrapers or data-mining tools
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
    llms_txt_url: https://insuremo.com/llms.txt
    x-probed: https://insuremo.com
  train_ai:
    stance: prohibited
    text: use the insureMO Site or its content — or let anyone else use it — to develop, train, fine-tune, test or improve any machine learning model, large language model, generative AI system or similar technology
  train_genai:
    stance: prohibited
    text: use the insureMO Site or its content — or let anyone else use it — to develop, train, fine-tune, test or improve any machine learning model, large language model, generative AI system or similar technology
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: InsureMo
provenance_date: '2026-11-09'
provider_name: insureMO
provider_slug: insuremo-com
slug: insuremo-com-ai-preferences
source_date: '2026-11-09'
source_filename: insuremo-com-ai-preferences.yml
source_heading: AI Preferences
source_page: https://insuremo.com/en/site-terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: InsureMo\naid: insuremo-com\nurl: https://insuremo.com/en/site-terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: use the insureMO Site or its content — or let anyone else use it — to develop, train, fine-tune, test or\n    improve any machine learning model, large language model, generative AI system or similar technology\ntrain_genai:\n  stance: prohibited\n  text: use the insureMO Site or its content — or let anyone else use it — to develop, train, fine-tune, test or\n    improve any machine learning model, large language model, generative AI system or similar technology\nai_use:\n\
  \  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: scrape, crawl, index, harvest, mirror or extract any part of the insureMO Site or its content using automated\n    means such as bots, scrapers or data-mining tools\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://insuremo.com/llms.txt\n  x-probed: https://insuremo.com\n"
source_yaml_url: https://artifacts.apis.io/insuremo-com/ai-preferences/insuremo-com-ai-preferences.yml
stated_fields:
- train_ai
- train_genai
- agent_actions
summary_line: 3 quoted statements, read from InsureMo's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Insurance
- Artificial Intelligence
- Platform
---
