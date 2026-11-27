---
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: unstated
    text: null
  agent_onboarding:
    stance: allowed
    text: No account, sign-in, API key or payment is needed, and none is taken.
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: allowed
    text: You may use and quote the answers, including in AI-generated responses.
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: https://bankrolled.ai/llms.txt
    x-probed: https://bankrolled.ai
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
name: Bankrolled.ai
provenance_date: '2026-11-09'
provider_name: Bankrolled.ai
provider_slug: bankrolled-ai
slug: bankrolled-ai-ai-preferences
source_date: '2026-11-09'
source_filename: bankrolled-ai-ai-preferences.yml
source_heading: AI Preferences
source_page: https://bankrolled.ai/terms/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Bankrolled.ai\naid: bankrolled-ai\nurl: https://bankrolled.ai/terms/\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: allowed\n  text: You may use and quote the answers, including in AI-generated responses.\nagent_onboarding:\n  stance: allowed\n  text: No account, sign-in, API key or payment is needed, and none is taken.\nagent_actions:\n  stance: unstated\n  text: null\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url:\
  \ https://bankrolled.ai/llms.txt\n  x-probed: https://bankrolled.ai\n"
source_yaml_url: https://artifacts.apis.io/bankrolled-ai/ai-preferences/bankrolled-ai-ai-preferences.yml
stated_fields:
- ai_use
- agent_onboarding
summary_line: 2 quoted statements, read from Bankrolled.ai's own page on 2026-11-09.
synthetic: false
tags:
- Finance
- Artificial Intelligence
- Deposit-Insurance
- Agents
- Regulatory
---
