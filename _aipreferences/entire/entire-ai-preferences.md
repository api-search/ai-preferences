---
claim_count: 4
description: ''
doc:
  agent_actions:
    stance: conditional
    text: You may authorize automated agents, tools, or integrations (for example, AI agents, CI systems, or other automated tooling) to access our services under your account or through credentials you issue.
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: allowed
    text: We may use your content and imported content to operate AI features that you invoke as part of our services (for example, summarization, search, indexing, or analysis features).
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: true
    llms_txt_url: https://entire.com/llms.txt
    x-probed: https://entire.io
  train_ai:
    stance: conditional
    text: Any use of your content for AI model training beyond what is described in this section requires your separate, affirmative opt-in.
  train_genai:
    stance: prohibited
    text: We do not use your content or imported content to train generative AI models for general use outside our services.
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Entire
provenance_date: '2026-11-09'
provider_name: Entire
provider_slug: entire
slug: entire-ai-preferences
source_date: '2026-11-09'
source_filename: entire-ai-preferences.yml
source_heading: AI Preferences
source_page: https://entire.com/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Entire\naid: entire\nurl: https://entire.com/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: conditional\n  text: Any use of your content for AI model training beyond what is described in this section requires your separate,\n    affirmative opt-in.\ntrain_genai:\n  stance: prohibited\n  text: We do not use your content or imported content to train generative AI models for general use outside our\n    services.\nai_use:\n  stance: allowed\n  text: We may use your content and imported content to operate AI features that you invoke as part of our services\n    (for example, summarization, search, indexing,\
  \ or analysis features).\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: conditional\n  text: You may authorize automated agents, tools, or integrations (for example, AI agents, CI systems, or other\n    automated tooling) to access our services under your account or through credentials you issue.\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: true\n  ai_txt_url: null\n  llms_txt_url: https://entire.com/llms.txt\n  x-probed: https://entire.io\n"
source_yaml_url: https://artifacts.apis.io/entire/ai-preferences/entire-ai-preferences.yml
stated_fields:
- train_ai
- train_genai
- ai_use
- agent_actions
summary_line: 4 quoted statements, read from Entire's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Developer Tools
- Developer Platform
- Version Control
- Git Hosting
- AI Agents
- Agent Infrastructure
- CLI
---
