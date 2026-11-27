---
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: conditional
    text: You may authorize compatible AI clients to use Ask the Grid through MCP. Review the requested OAuth access before approving it and revoke connections you no longer use.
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
    llms_txt_url: https://askthegrid.com/llms.txt
    x-probed: https://askthegrid.com
  train_ai:
    stance: prohibited
    text: We do not use your content to train or fine-tune AI models, and under their commercial terms with us, our AI model providers may not train their models on it.
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Ask the Grid
provenance_date: '2026-11-09'
provider_name: Ask the Grid
provider_slug: askthegrid-com
slug: askthegrid-com-ai-preferences
source_date: '2026-11-09'
source_filename: askthegrid-com-ai-preferences.yml
source_heading: AI Preferences
source_page: https://askthegrid.com/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Ask the Grid\naid: askthegrid-com\nurl: https://askthegrid.com/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: We do not use your content to train or fine-tune AI models, and under their commercial terms with us, our\n    AI model providers may not train their models on it.\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: conditional\n  text: You may authorize compatible AI clients to use Ask the Grid through MCP. Review the requested OAuth access\n    before\
  \ approving it and revoke connections you no longer use.\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://askthegrid.com/llms.txt\n  x-probed: https://askthegrid.com\n"
source_yaml_url: https://artifacts.apis.io/askthegrid-com/ai-preferences/askthegrid-com-ai-preferences.yml
stated_fields:
- train_ai
- agent_actions
summary_line: 2 quoted statements, read from Ask the Grid's own page on 2026-11-09.
synthetic: false
tags:
- Energy
- Data
- Mapping
- Real-Time
- Analytics
---
