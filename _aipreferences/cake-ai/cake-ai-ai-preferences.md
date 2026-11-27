---
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: “crawls,” “scrapes,” or “spiders” any page, data, or portion of or relating to the Services or Content (through use of manual or automated means)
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
    x-probed: https://www.cake.ai
  train_ai:
    stance: conditional
    text: (i) to develop foundational models or other large scale models that compete with AI Features
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Cake
provenance_date: '2026-11-09'
provider_name: Cake
provider_slug: cake-ai
slug: cake-ai-ai-preferences
source_date: '2026-11-09'
source_filename: cake-ai-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.cake.ai/terms-of-use
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Cake\naid: cake-ai\nurl: https://www.cake.ai/terms-of-use\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: conditional\n  text: (i) to develop foundational models or other large scale models that compete with AI Features\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: “crawls,” “scrapes,” or “spiders” any page, data, or portion of or relating to the Services or Content (through\n    use of manual or automated means)\nagent_purchases:\n  stance: unstated\n  text: null\n\
  signals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://www.cake.ai\n"
source_yaml_url: https://artifacts.apis.io/cake-ai/ai-preferences/cake-ai-ai-preferences.yml
stated_fields:
- train_ai
- agent_actions
summary_line: 2 quoted statements, read from Cake's own page on 2026-11-09.
synthetic: false
tags:
- AI Platform
- Regulated Industries
- Coding Agents
- Data Extraction
- Enterprise AI
- Governance
- Security
---
