---
claim_count: 3
description: ''
doc:
  agent_actions:
    stance: conditional
    text: 'Grants are scope-by-scope: ticking post doesn''t grant dm .'
  agent_onboarding:
    stance: prohibited
    text: You must be a real human, not an organization, bot, or shared account.
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: conditional
    text: every tool the hosted client invokes returns data to their servers, where their AI runs the next reasoning step.
  signals:
    ai_txt_url: null
    aipref_header: null
    content_signals: null
    llms_txt_url: null
    x-probed: https://caulo.ai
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
name: Caulo
provenance_date: '2026-11-09'
provider_name: Caulo
provider_slug: caulo-ai
slug: caulo-ai-ai-preferences
source_date: '2026-11-09'
source_filename: caulo-ai-ai-preferences.yml
source_heading: AI Preferences
source_page: https://caulo.ai/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Caulo\naid: caulo-ai\nurl: https://caulo.ai/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: conditional\n  text: every tool the hosted client invokes returns data to their servers, where their AI runs the next reasoning\n    step.\nagent_onboarding:\n  stance: prohibited\n  text: You must be a real human, not an organization, bot, or shared account.\nagent_actions:\n  stance: conditional\n  text: 'Grants are scope-by-scope: ticking post doesn''t grant dm .'\nagent_purchases:\n  stance: unstated\n  text: null\n\
  signals:\n  aipref_header: null\n  content_signals: null\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://caulo.ai\n"
source_yaml_url: https://artifacts.apis.io/caulo-ai/ai-preferences/caulo-ai-ai-preferences.yml
stated_fields:
- ai_use
- agent_onboarding
- agent_actions
summary_line: 3 quoted statements, read from Caulo's own page on 2026-11-09.
synthetic: false
tags:
- Artificial Intelligence
- Social
- Networks
- Agents
- Platform
---
