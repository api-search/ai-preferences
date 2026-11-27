---
api_specs:
- filename: stratalize-com-x402-api-openapi.yml
  format: yaml
  label: stratalize-com X402 API
  slug: stratalize-com-x402-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stratalize-com/openapi/stratalize-com-x402-api-openapi.yml
claim_count: 3
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: Use automated means to scrape, crawl, or extract data from the Platform other than through designated APIs.
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: allowed
    text: AI inference is performed via the Anthropic API under an enterprise agreement that prohibits using API content for model training.
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: https://www.stratalize.com/llms.txt
    x-probed: https://stratalize.com
  train_ai:
    stance: prohibited
    text: Stratalize does not use Customer Data to train AI models.
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: stratalize-com
provenance_date: '2026-11-10'
provider_name: stratalize-com
provider_slug: stratalize-com
slug: stratalize-com-ai-preferences
source_date: '2026-11-10'
source_filename: stratalize-com-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.stratalize.com/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: stratalize-com\naid: stratalize-com\nurl: https://www.stratalize.com/terms\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: Stratalize does not use Customer Data to train AI models.\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: allowed\n  text: AI inference is performed via the Anthropic API under an enterprise agreement that prohibits using API content\n    for model training.\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: Use automated means to scrape, crawl, or extract data from the Platform other than through\
  \ designated APIs.\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://www.stratalize.com/llms.txt\n  x-probed: https://stratalize.com\n"
source_yaml_url: https://artifacts.apis.io/stratalize-com/ai-preferences/stratalize-com-ai-preferences.yml
stated_fields:
- train_ai
- ai_use
- agent_actions
summary_line: 3 quoted statements, read from stratalize-com's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Construction
- Project Controls
- Schedule Management
- Artificial Intelligence
- Compliance
---
