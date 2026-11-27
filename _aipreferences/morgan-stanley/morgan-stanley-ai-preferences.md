---
claim_count: 4
description: ''
doc:
  agent_actions:
    stance: conditional
    text: You represent and warrant that you will not carry out any scraping, harvesting or extraction of any Data, whether manually, automatically, via bots, or otherwise, except to the extent expressly enabled by an MCP.
  agent_onboarding:
    stance: conditional
    text: we may approve an Authentication Method for use by a Platform, application, automated system or other non-human identity.
  agent_purchases:
    source: https://us.etrade.com/l/f/agreement-library/api-developer-licensing-agreement
    stance: conditional
    text: The Developer shall not create, initiate, or route any order on behalf of a third-party through the API unless the Developer has received explicit, contemporaneous instructions from the third-party authorizing such action.
  ai_use:
    stance: conditional
    text: you must implement appropriate technical and organisational safeguards to prevent unauthorised or excessive access to Data or functionality
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: null
    x-probed: https://www.morganstanley.com
  train_ai:
    stance: unstated
    text: you will use such Data solely for the purposes set forth in these Terms and any MS Agreement
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Morgan Stanley
provenance_date: '2026-11-10'
provider_name: Morgan Stanley
provider_slug: morgan-stanley
slug: morgan-stanley-ai-preferences
source_date: '2026-11-10'
source_filename: morgan-stanley-ai-preferences.yml
source_heading: AI Preferences
source_page: https://developer.morganstanley.com/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Morgan Stanley\naid: morgan-stanley\nurl: https://developer.morganstanley.com/terms\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\n  sources:\n  - https://developer.morganstanley.com/terms\n  - https://us.etrade.com/l/f/agreement-library/api-developer-licensing-agreement\ntrain_ai:\n  stance: unstated\n  text: you will use such Data solely for the purposes set forth in these Terms and any MS Agreement\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: conditional\n  text: you must implement appropriate technical and organisational safeguards to prevent unauthorised or excessive\n    access to Data or functionality\n\
  agent_onboarding:\n  stance: conditional\n  text: we may approve an Authentication Method for use by a Platform, application, automated system or other non-human\n    identity.\nagent_actions:\n  stance: conditional\n  text: You represent and warrant that you will not carry out any scraping, harvesting or extraction of any Data,\n    whether manually, automatically, via bots, or otherwise, except to the extent expressly enabled by an MCP.\nagent_purchases:\n  stance: conditional\n  text: The Developer shall not create, initiate, or route any order on behalf of a third-party through the API\n    unless the Developer has received explicit, contemporaneous instructions from the third-party authorizing such\n    action.\n  source: https://us.etrade.com/l/f/agreement-library/api-developer-licensing-agreement\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://www.morganstanley.com\n"
source_yaml_url: https://artifacts.apis.io/morgan-stanley/ai-preferences/morgan-stanley-ai-preferences.yml
stated_fields:
- ai_use
- agent_onboarding
- agent_actions
- agent_purchases
summary_line: 4 quoted statements, read from Morgan Stanley's own page on 2026-11-10.
synthetic: false
tags:
- Finance
- Investment Banking
- Wealth Management
- Brokerage
- Market Data
- Trading
- Fortune 100
- United States
---
