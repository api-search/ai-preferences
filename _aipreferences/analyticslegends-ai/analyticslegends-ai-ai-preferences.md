---
claim_count: 3
description: ''
doc:
  agent_actions:
    stance: conditional
    text: extract it by automated means beyond what robots.txt allows
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: conditional
    text: Public content may be consulted and quoted by the answer engines and AI assistants named in /robots.txt and /llms.txt
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: true
    llms_txt_url: https://analyticslegends.ai/llms.txt
    x-probed: https://analyticslegends.ai
  train_ai:
    stance: prohibited
    text: using any page or feed as training, fine-tuning, distillation or evaluation data for a model
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Analytics Legends
provenance_date: '2026-11-09'
provider_name: Analytics Legends
provider_slug: analyticslegends-ai
slug: analyticslegends-ai-ai-preferences
source_date: '2026-11-09'
source_filename: analyticslegends-ai-ai-preferences.yml
source_heading: AI Preferences
source_page: https://analyticslegends.ai/terms/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Analytics Legends\naid: analyticslegends-ai\nurl: https://analyticslegends.ai/terms/\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: using any page or feed as training, fine-tuning, distillation or evaluation data for a model\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: conditional\n  text: Public content may be consulted and quoted by the answer engines and AI assistants named in /robots.txt\n    and /llms.txt\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: conditional\n  text: extract it by automated means beyond what robots.txt\
  \ allows\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: true\n  ai_txt_url: null\n  llms_txt_url: https://analyticslegends.ai/llms.txt\n  x-probed: https://analyticslegends.ai\n"
source_yaml_url: https://artifacts.apis.io/analyticslegends-ai/ai-preferences/analyticslegends-ai-ai-preferences.yml
stated_fields:
- train_ai
- ai_use
- agent_actions
summary_line: 3 quoted statements, read from Analytics Legends's own page on 2026-11-09.
synthetic: false
tags:
- Analytics
- SAP
- Artificial Intelligence
- Data
- Platform
---
