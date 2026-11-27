---
api_specs:
- filename: deepdna-ai-knowledge-api-openapi.yml
  format: yaml
  label: deepdna-ai Knowledge API
  slug: deepdna-ai-knowledge-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/deepdna-ai/openapi/deepdna-ai-knowledge-api-openapi.yml
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: conditional
    text: Use automated tools (bots, scrapers, crawlers) to access or extract data from the DeepDNA website, except as permitted by our robots.txt file or through the API and the MCP server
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
    llms_txt_url: https://deepdna.ai/llms.txt
    x-probed: https://deepdna.ai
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
name: deepdna-ai
provenance_date: '2026-11-09'
provider_name: deepdna-ai
provider_slug: deepdna-ai
slug: deepdna-ai-ai-preferences
source_date: '2026-11-09'
source_filename: deepdna-ai-ai-preferences.yml
source_heading: AI Preferences
source_page: https://deepdna.ai/terms/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: deepdna-ai\naid: deepdna-ai\nurl: https://deepdna.ai/terms/\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: conditional\n  text: Use automated tools (bots, scrapers, crawlers) to access or extract data from the DeepDNA website, except\n    as permitted by our robots.txt file or through the API and the MCP server\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals:\
  \ false\n  ai_txt_url: null\n  llms_txt_url: https://deepdna.ai/llms.txt\n  x-probed: https://deepdna.ai\n"
source_yaml_url: https://artifacts.apis.io/deepdna-ai/ai-preferences/deepdna-ai-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from deepdna-ai's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Pharmacogenomics
- MCP
- AI Agents
- Genomics
- Healthcare
---
