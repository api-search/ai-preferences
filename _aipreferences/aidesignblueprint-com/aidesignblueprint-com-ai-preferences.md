---
api_specs:
- filename: aidesignblueprint-com-openapi-generated.yml
  format: yaml
  label: AI Design Blueprint API
  slug: aidesignblueprint-com-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aidesignblueprint-com/openapi/_ae-authored/aidesignblueprint-com-openapi-generated.yml
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: conditional
    text: signals.feedback is open to all callers (including unauthenticated agents) but must only be called when the user explicitly requests it
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: allowed
    text: Generating each reply sends the conversation to a model provider
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: https://aidesignblueprint.com/llms.txt
    x-probed: https://aidesignblueprint.com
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
name: AI Design Blueprint
provenance_date: '2026-11-09'
provider_name: AI Design Blueprint
provider_slug: aidesignblueprint-com
slug: aidesignblueprint-com-ai-preferences
source_date: '2026-11-09'
source_filename: aidesignblueprint-com-ai-preferences.yml
source_heading: AI Preferences
source_page: https://aidesignblueprint.com/en/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: AI Design Blueprint\naid: aidesignblueprint-com\nurl: https://aidesignblueprint.com/en/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: allowed\n  text: Generating each reply sends the conversation to a model provider\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: conditional\n  text: signals.feedback is open to all callers (including unauthenticated agents) but must only be called when\n    the user explicitly requests it\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n\
  \  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://aidesignblueprint.com/llms.txt\n  x-probed: https://aidesignblueprint.com\n"
source_yaml_url: https://artifacts.apis.io/aidesignblueprint-com/ai-preferences/aidesignblueprint-com-ai-preferences.yml
stated_fields:
- ai_use
- agent_actions
summary_line: 2 quoted statements, read from AI Design Blueprint's own page on 2026-11-09.
synthetic: false
tags:
- Artificial Intelligence
- AI Agents
- Design
- Platform
- Blueprints
---
