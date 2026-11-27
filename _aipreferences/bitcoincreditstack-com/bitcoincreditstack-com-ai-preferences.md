---
claim_count: 3
description: ''
doc:
  agent_actions:
    stance: conditional
    text: Automated access to the Surfaces is made through the API and the MCP Server, according to their public documentation.
  agent_onboarding:
    stance: unstated
    text: No Surface creates a user account.
  agent_purchases:
    stance: allowed
    text: Payment is then made under x402, in USDC on the Base network.
  ai_use:
    stance: allowed
    text: which makes reading tools available to AI assistants and agents.
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: https://www.bitcoincreditstack.com/llms.txt
    x-probed: https://bitcoincreditstack.com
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
name: Aletheia Analytics SASU
provenance_date: '2026-11-09'
provider_name: Aletheia Analytics SASU
provider_slug: bitcoincreditstack-com
slug: bitcoincreditstack-com-ai-preferences
source_date: '2026-11-09'
source_filename: bitcoincreditstack-com-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.bitcoincreditstack.com/legal/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Aletheia Analytics SASU\naid: bitcoincreditstack-com\nurl: https://www.bitcoincreditstack.com/legal/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: allowed\n  text: which makes reading tools available to AI assistants and agents.\nagent_onboarding:\n  stance: unstated\n  text: No Surface creates a user account.\nagent_actions:\n  stance: conditional\n  text: Automated access to the Surfaces is made through the API and the MCP Server, according to their public documentation.\nagent_purchases:\n  stance: allowed\n\
  \  text: Payment is then made under x402, in USDC on the Base network.\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://www.bitcoincreditstack.com/llms.txt\n  x-probed: https://bitcoincreditstack.com\n"
source_yaml_url: https://artifacts.apis.io/bitcoincreditstack-com/ai-preferences/bitcoincreditstack-com-ai-preferences.yml
stated_fields:
- ai_use
- agent_actions
- agent_purchases
summary_line: 3 quoted statements, read from Aletheia Analytics SASU's own page on 2026-11-09.
synthetic: false
tags:
- Company
---
