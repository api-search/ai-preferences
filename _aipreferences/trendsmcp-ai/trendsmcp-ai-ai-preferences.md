---
api_specs:
- filename: trendsmcp-ai-trends-api-openapi.yml
  format: yaml
  label: trendsmcp-ai Trends API
  slug: trendsmcp-ai-trends-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trendsmcp-ai/openapi/trendsmcp-ai-trends-api-openapi.yml
claim_count: 4
description: ''
doc:
  agent_actions:
    stance: conditional
    text: scrape, harvest, or otherwise extract data from the Service through automated means other than the API within its documented quotas;
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: allowed
    text: That includes your own research, reports, presentations, internal tools, and use through an AI assistant or MCP client that you control.
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: https://www.trendsmcp.ai/llms.txt
    x-probed: https://trendsmcp.ai
  train_ai:
    stance: prohibited
    text: use Output to build, train, fine-tune, or improve any machine-learning model, large language model, search index, or competing trend or analytics product without our prior written consent;
  train_genai:
    stance: prohibited
    text: use Output to build, train, fine-tune, or improve any machine-learning model, large language model, search index, or competing trend or analytics product without our prior written consent;
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: trendsmcp-ai
provenance_date: '2026-11-10'
provider_name: trendsmcp-ai
provider_slug: trendsmcp-ai
slug: trendsmcp-ai-ai-preferences
source_date: '2026-11-10'
source_filename: trendsmcp-ai-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.trendsmcp.ai/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: trendsmcp-ai\naid: trendsmcp-ai\nurl: https://www.trendsmcp.ai/terms\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: use Output to build, train, fine-tune, or improve any machine-learning model, large language model, search\n    index, or competing trend or analytics product without our prior written consent;\ntrain_genai:\n  stance: prohibited\n  text: use Output to build, train, fine-tune, or improve any machine-learning model, large language model, search\n    index, or competing trend or analytics product without our prior written consent;\nai_use:\n  stance: allowed\n  text: That\
  \ includes your own research, reports, presentations, internal tools, and use through an AI assistant\n    or MCP client that you control.\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: conditional\n  text: scrape, harvest, or otherwise extract data from the Service through automated means other than the API within\n    its documented quotas;\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://www.trendsmcp.ai/llms.txt\n  x-probed: https://trendsmcp.ai\n"
source_yaml_url: https://artifacts.apis.io/trendsmcp-ai/ai-preferences/trendsmcp-ai-ai-preferences.yml
stated_fields:
- train_ai
- train_genai
- ai_use
- agent_actions
summary_line: 4 quoted statements, read from trendsmcp-ai's own page on 2026-11-10.
synthetic: false
tags:
- Artificial Intelligence
- Trends
- Data
- Analytics
- MCP
- Company
---
