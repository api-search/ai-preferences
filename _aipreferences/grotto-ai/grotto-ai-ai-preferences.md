---
claim_count: 3
description: ''
doc:
  agent_actions:
    stance: unstated
    text: null
  agent_onboarding:
    stance: prohibited
    text: use automation to create accounts or engage in spam behavior
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: conditional
    text: The conversational AI coaching features are powered by a combination of proprietary and third-party AI models and may reference your uploaded documents, property information, and leasing interaction data to provide relevant responses.
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: null
    x-probed: https://grotto.ai
  train_ai:
    stance: prohibited
    text: User further acknowledges that no user-uploaded content or personal information is used to train Grotto's AI models.
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Grotto AI
provenance_date: '2026-11-09'
provider_name: Grotto AI
provider_slug: grotto-ai
slug: grotto-ai-ai-preferences
source_date: '2026-11-09'
source_filename: grotto-ai-ai-preferences.yml
source_heading: AI Preferences
source_page: https://grotto.ai/terms-and-conditions
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Grotto AI\naid: grotto-ai\nurl: https://grotto.ai/terms-and-conditions\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\n  truncated: true\ntrain_ai:\n  stance: prohibited\n  text: User further acknowledges that no user-uploaded content or personal information is used to train Grotto's\n    AI models.\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: conditional\n  text: The conversational AI coaching features are powered by a combination of proprietary and third-party AI models\n    and may reference your uploaded documents, property information, and leasing interaction data to provide relevant\n    responses.\n\
  agent_onboarding:\n  stance: prohibited\n  text: use automation to create accounts or engage in spam behavior\nagent_actions:\n  stance: unstated\n  text: null\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://grotto.ai\n"
source_yaml_url: https://artifacts.apis.io/grotto-ai/ai-preferences/grotto-ai-ai-preferences.yml
stated_fields:
- train_ai
- ai_use
- agent_onboarding
summary_line: 3 quoted statements, read from Grotto AI's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Artificial Intelligence
- Multifamily
- Leasing
- Sales Coaching
- PropTech
- Real Estate
- Conversation Intelligence
- Machine Learning
- Natural Language Processing
- Image Analysis
- Data Insights
---
