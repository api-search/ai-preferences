---
claim_count: 3
description: ''
doc:
  agent_actions:
    stance: conditional
    text: You may connect an outside AI app or assistant, such as ChatGPT or Claude, to your account through our connector.
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: allowed
    text: AI features may process your financial data to generate personalized responses.
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: https://beyondpayday.com/llms.txt
    x-probed: https://beyondpayday.com
  train_ai:
    stance: prohibited
    text: Your financial data is not used to train AI models.
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Beyond Payday
provenance_date: '2026-11-09'
provider_name: Beyond Payday
provider_slug: beyondpayday-com
slug: beyondpayday-com-ai-preferences
source_date: '2026-11-09'
source_filename: beyondpayday-com-ai-preferences.yml
source_heading: AI Preferences
source_page: https://beyondpayday.com/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Beyond Payday\naid: beyondpayday-com\nurl: https://beyondpayday.com/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: Your financial data is not used to train AI models.\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: allowed\n  text: AI features may process your financial data to generate personalized responses.\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: conditional\n  text: You may connect an outside AI app or assistant, such as ChatGPT or Claude, to your account through our connector.\nagent_purchases:\n  stance: unstated\n\
  \  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://beyondpayday.com/llms.txt\n  x-probed: https://beyondpayday.com\n"
source_yaml_url: https://artifacts.apis.io/beyondpayday-com/ai-preferences/beyondpayday-com-ai-preferences.yml
stated_fields:
- train_ai
- ai_use
- agent_actions
summary_line: 3 quoted statements, read from Beyond Payday's own page on 2026-11-09.
synthetic: false
tags:
- Financial Planning
- Retirement Planning
- Household Budgeting
- Personal Finance
- AI Assistant
- Debt Payoff
- Financial-Tools
---
