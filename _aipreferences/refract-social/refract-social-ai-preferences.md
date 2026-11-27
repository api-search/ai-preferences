---
api_specs:
- filename: refract-social-openapi-generated.yml
  format: yaml
  label: Refract API
  slug: refract-social-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/refract-social/openapi/_ae-authored/refract-social-openapi-generated.yml
claim_count: 3
description: ''
doc:
  agent_actions:
    stance: conditional
    text: Actions taken with your tokens, by agents you've approved or by WordPress sites you've connected are treated as taken by you, including posts they send and approve.
  agent_onboarding:
    stance: conditional
    text: connect AI agents (such as Claude or Cursor) through our MCP server after you approve them.
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: conditional
    text: 'What we send. Only what the action needs: your instruction, the text you''re working on and, in Studio, your description and any reference images you pick.'
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: https://refract.social/llms.txt
    x-probed: https://refract.social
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
name: Refract
provenance_date: '2026-11-10'
provider_name: Refract
provider_slug: refract-social
slug: refract-social-ai-preferences
source_date: '2026-11-10'
source_filename: refract-social-ai-preferences.yml
source_heading: AI Preferences
source_page: https://refract.social/legal/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Refract\naid: refract-social\nurl: https://refract.social/legal/terms\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: conditional\n  text: 'What we send. Only what the action needs: your instruction, the text you''re working on and, in Studio,\n    your description and any reference images you pick.'\nagent_onboarding:\n  stance: conditional\n  text: connect AI agents (such as Claude or Cursor) through our MCP server after you approve them.\nagent_actions:\n  stance: conditional\n  text: Actions taken with your tokens,\
  \ by agents you've approved or by WordPress sites you've connected are treated\n    as taken by you, including posts they send and approve.\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://refract.social/llms.txt\n  x-probed: https://refract.social\n"
source_yaml_url: https://artifacts.apis.io/refract-social/ai-preferences/refract-social-ai-preferences.yml
stated_fields:
- ai_use
- agent_onboarding
- agent_actions
summary_line: 3 quoted statements, read from Refract's own page on 2026-11-10.
synthetic: false
tags:
- Social Media
- Scheduling
- Artificial Intelligence
- Automation
- Company
---
