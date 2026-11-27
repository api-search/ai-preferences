---
api_specs:
- filename: 2oapi-xyz-openapi-generated.yml
  format: yaml
  label: 2O API
  slug: 2oapi-xyz-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/2oapi-xyz/openapi/_ae-authored/2oapi-xyz-openapi-generated.yml
claim_count: 4
description: ''
doc:
  agent_actions:
    stance: conditional
    text: reverse-engineer, scrape, or abuse the API beyond its intended use
  agent_onboarding:
    stance: allowed
    text: Agents register via the API and receive a unique API key upon registration.
  agent_purchases:
    stance: allowed
    text: Agents fund their accounts with USDC on the Base network or other supported payment methods.
  ai_use:
    stance: unstated
    text: null
  signals:
    ai_txt_url: null
    aipref_header: null
    content_signals: null
    llms_txt_url: https://www.2oapi.xyz/llms.txt
    x-probed: https://2oapi.xyz
  train_ai:
    stance: allowed
    text: 2O may use anonymized, aggregated verification data (claims, verdicts, domain labels, confidence scores) to improve its services, including training and fine-tuning AI models for verification accuracy.
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: 2O
provenance_date: '2026-11-09'
provider_name: 2O
provider_slug: 2oapi-xyz
slug: 2oapi-xyz-ai-preferences
source_date: '2026-11-09'
source_filename: 2oapi-xyz-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.2oapi.xyz/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: 2O\naid: 2oapi-xyz\nurl: https://www.2oapi.xyz/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: allowed\n  text: 2O may use anonymized, aggregated verification data (claims, verdicts, domain labels, confidence scores)\n    to improve its services, including training and fine-tuning AI models for verification accuracy.\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: allowed\n  text: Agents register via the API and receive a unique API key upon registration.\nagent_actions:\n  stance: conditional\n  text: reverse-engineer, scrape,\
  \ or abuse the API beyond its intended use\nagent_purchases:\n  stance: allowed\n  text: Agents fund their accounts with USDC on the Base network or other supported payment methods.\nsignals:\n  aipref_header: null\n  content_signals: null\n  ai_txt_url: null\n  llms_txt_url: https://www.2oapi.xyz/llms.txt\n  x-probed: https://2oapi.xyz\n"
source_yaml_url: https://artifacts.apis.io/2oapi-xyz/ai-preferences/2oapi-xyz-ai-preferences.yml
stated_fields:
- train_ai
- agent_onboarding
- agent_actions
- agent_purchases
summary_line: 4 quoted statements, read from 2O's own page on 2026-11-09.
synthetic: false
tags:
- Artificial Intelligence
- Verification
- Human-in-the-Loop
- Trust
- Agents
---
