---
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: Access the Services through automated means (including bots, scrapers, or crawlers) other than interfaces provided by Ploy
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: conditional
    text: The Services include AI-powered features that may generate marketing content, campaign recommendations, audience insights, and other outputs (“AI Outputs”).
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: true
    llms_txt_url: https://ploy.ai/llms.txt
    x-probed: https://ploy.ai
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
name: Ploy
provenance_date: '2026-11-10'
provider_name: Ploy
provider_slug: ploy
slug: ploy-ai-preferences
source_date: '2026-11-10'
source_filename: ploy-ai-preferences.yml
source_heading: AI Preferences
source_page: https://ploy.ai/terms-of-service
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Ploy\naid: ploy\nurl: https://ploy.ai/terms-of-service\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: conditional\n  text: The Services include AI-powered features that may generate marketing content, campaign recommendations,\n    audience insights, and other outputs (“AI Outputs”).\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: Access the Services through automated means (including bots, scrapers, or crawlers) other than interfaces\n    provided by Ploy\nagent_purchases:\n\
  \  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: true\n  ai_txt_url: null\n  llms_txt_url: https://ploy.ai/llms.txt\n  x-probed: https://ploy.ai\n"
source_yaml_url: https://artifacts.apis.io/ploy/ai-preferences/ploy-ai-preferences.yml
stated_fields:
- ai_use
- agent_actions
summary_line: 2 quoted statements, read from Ploy's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Marketing
- Marketing Automation
- Artificial Intelligence
- AI Agents
- SEO
- Website Builder
- Growth
- Advertising
- Webhook
- CLI
- Agent Skills
---
