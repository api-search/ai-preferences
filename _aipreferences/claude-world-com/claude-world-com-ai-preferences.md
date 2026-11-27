---
api_specs:
- filename: claude-world-com-openapi-generated.yml
  format: yaml
  label: ClaudeWorld API
  slug: claude-world-com-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/claude-world-com/openapi/_ae-authored/claude-world-com-openapi-generated.yml
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: conditional
    text: Scrape or collect data without permission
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
    ai_txt_url: https://claude-world.com/ai.txt
    aipref_header: false
    content_signals: false
    llms_txt_url: https://claude-world.com/llms.txt
    x-probed: https://claude-world.com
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
name: ClaudeWorld
provenance_date: '2026-11-09'
provider_name: ClaudeWorld
provider_slug: claude-world-com
slug: claude-world-com-ai-preferences
source_date: '2026-11-09'
source_filename: claude-world-com-ai-preferences.yml
source_heading: AI Preferences
source_page: https://claude-world.com/legal/terms/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: ClaudeWorld\naid: claude-world-com\nurl: https://claude-world.com/legal/terms/\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: conditional\n  text: Scrape or collect data without permission\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: https://claude-world.com/ai.txt\n  llms_txt_url: https://claude-world.com/llms.txt\n  x-probed: https://claude-world.com\n"
source_yaml_url: https://artifacts.apis.io/claude-world-com/ai-preferences/claude-world-com-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from ClaudeWorld's own page on 2026-11-09.
synthetic: false
tags:
- Artificial Intelligence
- Developer Tools
- Documentation
- Open Source
- Community
---
