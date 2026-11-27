---
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: unstated
    text: null
  agent_onboarding:
    stance: prohibited
    text: use software or automated agents or scripts to produce multiple accounts on the Services
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: allowed
    text: The AI Interviewer leverages certain third-party services or applications to power the AI Interviewer function. By using these functions, you hereby consent and authorize Dialogue to share any Participant Data you provide with one or more third party providers
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: true
    llms_txt_url: null
    x-probed: https://dialogueai.com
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
name: Dialogue AI
provenance_date: '2026-11-09'
provider_name: Dialogue AI
provider_slug: dialogue-ai
slug: dialogue-ai-ai-preferences
source_date: '2026-11-09'
source_filename: dialogue-ai-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.dialogueai.com/terms-of-service
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Dialogue AI\naid: dialogue-ai\nurl: https://www.dialogueai.com/terms-of-service\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\n  truncated: true\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: allowed\n  text: The AI Interviewer leverages certain third-party services or applications to power the AI Interviewer function.\n    By using these functions, you hereby consent and authorize Dialogue to share any Participant Data you provide\n    with one or more third party providers\nagent_onboarding:\n  stance: prohibited\n  text: use software or automated agents or\
  \ scripts to produce multiple accounts on the Services\nagent_actions:\n  stance: unstated\n  text: null\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: true\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://dialogueai.com\n"
source_yaml_url: https://artifacts.apis.io/dialogue-ai/ai-preferences/dialogue-ai-ai-preferences.yml
stated_fields:
- ai_use
- agent_onboarding
summary_line: 2 quoted statements, read from Dialogue AI's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Market Research
- Customer Research
- User Research
- Artificial Intelligence
- AI Interviews
- Voice of Customer
- Product Discovery
- Insights
---
