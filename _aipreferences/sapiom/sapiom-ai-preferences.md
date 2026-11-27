---
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: conditional
    text: to use any robot, spider, scraper, crawler, or other automated means to access the Services without our prior written consent (except for reasonable search-engine indexing)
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
    llms_txt_url: null
    x-probed: https://www.sapiom.ai
  train_ai:
    stance: prohibited
    text: to use Sapiom Content or the Services to train an algorithm or model, perform data mining unrelated to your integration, or generate outputs or derivative works that replicate Sapiom Content, except as expressly permitted by these Terms of Use
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Sapiom
provenance_date: '2026-11-10'
provider_name: Sapiom
provider_slug: sapiom
slug: sapiom-ai-preferences
source_date: '2026-11-10'
source_filename: sapiom-ai-preferences.yml
source_heading: AI Preferences
source_page: https://docs.sapiom.ai/terms-of-use
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Sapiom\naid: sapiom\nurl: https://docs.sapiom.ai/terms-of-use\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: to use Sapiom Content or the Services to train an algorithm or model, perform data mining unrelated to your\n    integration, or generate outputs or derivative works that replicate Sapiom Content, except as expressly permitted\n    by these Terms of Use\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: conditional\n  text: to use any robot, spider, scraper, crawler,\
  \ or other automated means to access the Services without our\n    prior written consent (except for reasonable search-engine indexing)\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://www.sapiom.ai\n"
source_yaml_url: https://artifacts.apis.io/sapiom/ai-preferences/sapiom-ai-preferences.yml
stated_fields:
- train_ai
- agent_actions
summary_line: 2 quoted statements, read from Sapiom's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Artificial Intelligence
- AI Agents
- Agent Infrastructure
- MCP
- API Gateway
- Payments
- Agentic Commerce
- Developer Tools
- SDK
---
