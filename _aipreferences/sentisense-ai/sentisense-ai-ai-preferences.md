---
api_specs:
- filename: sentisense-ai-openapi-generated.yml
  format: yaml
  label: sentisense-ai API
  slug: sentisense-ai-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sentisense-ai/openapi/_ae-authored/sentisense-ai-openapi-generated.yml
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: Use automated systems (bots, scrapers) to access the Platform without permission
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
    llms_txt_url: https://sentisense.ai/llms.txt
    x-probed: https://sentisense.ai
  train_ai:
    stance: prohibited
    text: Systematically extract, enumerate, or copy the SentiSense Ontology, whether at once or over time, or use it to build, seed, or train a competing dataset or knowledge base.
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: sentisense-ai
provenance_date: '2026-11-10'
provider_name: sentisense-ai
provider_slug: sentisense-ai
slug: sentisense-ai-ai-preferences
source_date: '2026-11-10'
source_filename: sentisense-ai-ai-preferences.yml
source_heading: AI Preferences
source_page: https://sentisense.ai/agreement/Terms-of-Service.pdf
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: sentisense-ai\naid: sentisense-ai\nurl: https://sentisense.ai/agreement/Terms-of-Service.pdf\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: Systematically extract, enumerate, or copy the SentiSense Ontology, whether at once or over time, or use\n    it to build, seed, or train a competing dataset or knowledge base.\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: Use automated systems (bots, scrapers) to access the Platform without permission\n\
  agent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://sentisense.ai/llms.txt\n  x-probed: https://sentisense.ai\n"
source_yaml_url: https://artifacts.apis.io/sentisense-ai/ai-preferences/sentisense-ai-ai-preferences.yml
stated_fields:
- train_ai
- agent_actions
summary_line: 2 quoted statements, read from sentisense-ai's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Artificial Intelligence
- Analytics
- Machine Learning
- Enterprise
---
