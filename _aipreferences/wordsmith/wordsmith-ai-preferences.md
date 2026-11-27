---
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: use any robot, spider, scraper or other automated means to access the Wordsmith AI Solution and/or our Services, including any content or information obtained from their use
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
    llms_txt_url: https://www.wordsmith.ai/llms.txt
    x-probed: https://www.wordsmith.ai
  train_ai:
    stance: prohibited
    text: will not use Inputs or Outputs (each as defined in clauses 6.1.1 and 6.1.3 respectively) to train the Wordsmith AI Solution except for your (and your authorised users') sole use and benefit.
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Wordsmith
provenance_date: '2026-11-10'
provider_name: Wordsmith
provider_slug: wordsmith
slug: wordsmith-ai-preferences
source_date: '2026-11-10'
source_filename: wordsmith-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.wordsmith.ai/terms-of-service
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Wordsmith\naid: wordsmith\nurl: https://www.wordsmith.ai/terms-of-service\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: will not use Inputs or Outputs (each as defined in clauses 6.1.1 and 6.1.3 respectively) to train the Wordsmith\n    AI Solution except for your (and your authorised users') sole use and benefit.\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: use any robot, spider, scraper or other automated means to access the Wordsmith AI\
  \ Solution and/or our Services,\n    including any content or information obtained from their use\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://www.wordsmith.ai/llms.txt\n  x-probed: https://www.wordsmith.ai\n"
source_yaml_url: https://artifacts.apis.io/wordsmith/ai-preferences/wordsmith-ai-preferences.yml
stated_fields:
- train_ai
- agent_actions
summary_line: 2 quoted statements, read from Wordsmith's own page on 2026-11-10.
synthetic: false
tags:
- Legal
- Legal Tech
- Legal AI
- In-House Legal
- General Counsel
- Contract Review
- Contract Lifecycle Management
- Document Generation
- Playbooks
- Templates
- AI Assistant
- AI Agents
- Slack
- Microsoft Teams
- Compliance
- Governance
- Risk Management
- Legal Engineering
- MCP
---
