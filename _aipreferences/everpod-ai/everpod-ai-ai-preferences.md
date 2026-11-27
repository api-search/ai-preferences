---
api_specs:
- filename: everpod-ai-openapi-generated.yml
  format: yaml
  label: Everpod API
  slug: everpod-ai-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/everpod-ai/openapi/_ae-authored/everpod-ai-openapi-generated.yml
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: conditional
    text: Don’t use your agent to spam, attack, or break the law.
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
    llms_txt_url: https://everpod.ai/llms.txt
    x-probed: https://everpod.ai
  train_ai:
    stance: prohibited
    text: We never use your Pod Content to train AI models, and we don’t sell it or use it for advertising.
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Everpod
provenance_date: '2026-11-09'
provider_name: Everpod
provider_slug: everpod-ai
slug: everpod-ai-ai-preferences
source_date: '2026-11-09'
source_filename: everpod-ai-ai-preferences.yml
source_heading: AI Preferences
source_page: https://everpod.ai/terms-of-service
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Everpod\naid: everpod-ai\nurl: https://everpod.ai/terms-of-service\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: We never use your Pod Content to train AI models, and we don’t sell it or use it for advertising.\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: conditional\n  text: Don’t use your agent to spam, attack, or break the law.\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n\
  \  llms_txt_url: https://everpod.ai/llms.txt\n  x-probed: https://everpod.ai\n"
source_yaml_url: https://artifacts.apis.io/everpod-ai/ai-preferences/everpod-ai-ai-preferences.yml
stated_fields:
- train_ai
- agent_actions
summary_line: 2 quoted statements, read from Everpod's own page on 2026-11-09.
synthetic: false
tags:
- Artificial Intelligence
- Cloud Computing
- Developer Tools
- Platform
- Agents
---
