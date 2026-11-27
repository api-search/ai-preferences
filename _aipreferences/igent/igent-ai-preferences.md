---
claim_count: 3
description: ''
doc:
  agent_actions:
    stance: unstated
    text: null
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: allowed
    text: Our service integrates AI technologies from OpenAI, Anthropic, and Google Gemini.
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: null
    x-probed: https://igent.ai
  train_ai:
    stance: prohibited
    text: iGent will not use Customer Data or Generated Content to train AI models.
  train_genai:
    stance: prohibited
    text: neither iGent nor its subprocessors (OpenAI, Anthropic, and Google Gemini) will use Generated Content to train AI models
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: iGent
provenance_date: '2026-11-09'
provider_name: iGent
provider_slug: igent
slug: igent-ai-preferences
source_date: '2026-11-09'
source_filename: igent-ai-preferences.yml
source_heading: AI Preferences
source_page: https://igent.ai/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: iGent\naid: igent\nurl: https://igent.ai/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: iGent will not use Customer Data or Generated Content to train AI models.\ntrain_genai:\n  stance: prohibited\n  text: neither iGent nor its subprocessors (OpenAI, Anthropic, and Google Gemini) will use Generated Content to\n    train AI models\nai_use:\n  stance: allowed\n  text: Our service integrates AI technologies from OpenAI, Anthropic, and Google Gemini.\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: unstated\n  text: null\nagent_purchases:\n  stance: unstated\n\
  \  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://igent.ai\n"
source_yaml_url: https://artifacts.apis.io/igent/ai-preferences/igent-ai-preferences.yml
stated_fields:
- train_ai
- train_genai
- ai_use
summary_line: 3 quoted statements, read from iGent's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Ai Enterprise Software
- Artificial Intelligence
- Software Development
- Coding Agents
- Developer Tools
- AI Agents
- Automation
- LLM
- Cloud Sandbox
---
