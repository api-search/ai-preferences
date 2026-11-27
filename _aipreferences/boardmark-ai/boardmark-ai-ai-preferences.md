---
api_specs:
- filename: boardmark-ai-openapi-generated.yml
  format: yaml
  label: BoardMark API
  slug: boardmark-ai-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/boardmark-ai/openapi/_ae-authored/boardmark-ai-openapi-generated.yml
claim_count: 3
description: ''
doc:
  agent_actions:
    stance: conditional
    text: An AI agent you connect acts with exactly your permissions in the Customer company its token belongs to.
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
    llms_txt_url: https://www.boardmark.ai/llms.txt
    x-probed: https://www.boardmark.ai
  train_ai:
    stance: prohibited
    text: We do not use Customer Content to train artificial intelligence models.
  train_genai:
    stance: prohibited
    text: We do not use Customer Content to train artificial intelligence models.
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: BoardMark
provenance_date: '2026-11-09'
provider_name: BoardMark
provider_slug: boardmark-ai
slug: boardmark-ai-ai-preferences
source_date: '2026-11-09'
source_filename: boardmark-ai-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.boardmark.ai/legal/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: BoardMark\naid: boardmark-ai\nurl: https://www.boardmark.ai/legal/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: We do not use Customer Content to train artificial intelligence models.\ntrain_genai:\n  stance: prohibited\n  text: We do not use Customer Content to train artificial intelligence models.\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: conditional\n  text: An AI agent you connect acts with exactly your permissions in the Customer company its token belongs to.\nagent_purchases:\n  stance: unstated\n\
  \  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://www.boardmark.ai/llms.txt\n  x-probed: https://www.boardmark.ai\n"
source_yaml_url: https://artifacts.apis.io/boardmark-ai/ai-preferences/boardmark-ai-ai-preferences.yml
stated_fields:
- train_ai
- train_genai
- agent_actions
summary_line: 3 quoted statements, read from BoardMark's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Software-as-a-Service
- Project Management
- Artificial Intelligence
- Collaboration
---
