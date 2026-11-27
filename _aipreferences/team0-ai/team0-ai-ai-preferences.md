---
claim_count: 3
description: ''
doc:
  agent_actions:
    stance: conditional
    text: Reads for the AI agents you connect, within the access you grant each one
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: allowed
    text: This includes processing by AI models to generate responses and insights.
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: https://team0.ai/llms.txt
    x-probed: https://team0.ai
  train_ai:
    stance: prohibited
    text: We do not use your data to train AI models.
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: team0-ai
provenance_date: '2026-11-10'
provider_name: team0-ai
provider_slug: team0-ai
slug: team0-ai-ai-preferences
source_date: '2026-11-10'
source_filename: team0-ai-ai-preferences.yml
source_heading: AI Preferences
source_page: https://team0.ai/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: team0-ai\naid: team0-ai\nurl: https://team0.ai/terms\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: We do not use your data to train AI models.\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: allowed\n  text: This includes processing by AI models to generate responses and insights.\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: conditional\n  text: Reads for the AI agents you connect, within the access you grant each one\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n\
  \  ai_txt_url: null\n  llms_txt_url: https://team0.ai/llms.txt\n  x-probed: https://team0.ai\n"
source_yaml_url: https://artifacts.apis.io/team0-ai/ai-preferences/team0-ai-ai-preferences.yml
stated_fields:
- train_ai
- ai_use
- agent_actions
summary_line: 3 quoted statements, read from team0-ai's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Artificial Intelligence
- Enterprise
- Knowledge Management
- Automation
---
