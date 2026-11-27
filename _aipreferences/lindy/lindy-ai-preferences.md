---
claim_count: 4
description: ''
doc:
  agent_actions:
    stance: conditional
    text: You may use the automation, agent, and computer-use features we provide or expressly authorize to perform tasks on your behalf, subject to these Legal Terms.
  agent_onboarding:
    stance: prohibited
    text: creating user accounts by automated means or under false pretenses.
  agent_purchases:
    stance: prohibited
    text: Use a buying agent or purchasing agent to make purchases on the Services.
  ai_use:
    stance: unstated
    text: null
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: https://www.lindy.ai/llms.txt
    x-probed: https://www.lindy.ai
  train_ai:
    stance: prohibited
    text: We do not use your Contributions to train AI models, and our AI model providers have agreed not to use them to train their models.
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Lindy
provenance_date: '2026-11-09'
provider_name: Lindy
provider_slug: lindy
slug: lindy-ai-preferences
source_date: '2026-11-09'
source_filename: lindy-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.lindy.ai/terms-of-service
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Lindy\naid: lindy\nurl: https://www.lindy.ai/terms-of-service\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\n  truncated: true\ntrain_ai:\n  stance: prohibited\n  text: We do not use your Contributions to train AI models, and our AI model providers have agreed not to use them\n    to train their models.\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: prohibited\n  text: creating user accounts by automated means or under false pretenses.\nagent_actions:\n  stance: conditional\n  text: You may use the automation, agent, and computer-use features we provide\
  \ or expressly authorize to perform\n    tasks on your behalf, subject to these Legal Terms.\nagent_purchases:\n  stance: prohibited\n  text: Use a buying agent or purchasing agent to make purchases on the Services.\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://www.lindy.ai/llms.txt\n  x-probed: https://www.lindy.ai\n"
source_yaml_url: https://artifacts.apis.io/lindy/ai-preferences/lindy-ai-preferences.yml
stated_fields:
- train_ai
- agent_onboarding
- agent_actions
- agent_purchases
summary_line: 4 quoted statements, read from Lindy's own page on 2026-11-09.
synthetic: false
tags:
- AI Agents
- AI Automation
- MCP
- Workflow Automation
- Virtual Assistant
- Productivity
- Email
- Meetings
- Slack
- A2A
---
