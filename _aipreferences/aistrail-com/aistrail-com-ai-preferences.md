---
claim_count: 3
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: circumvent or probe the limits, authentication or security of the Service, scan it for vulnerabilities without our written permission, or send traffic meant to overload it;
  agent_onboarding:
    stance: prohibited
    text: create accounts by automated means or scrape the dashboard, the live map or the coverage map;
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: allowed
    text: The MCP server lets AI assistants use the Service as a tool.
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: null
    x-probed: https://aistrail.com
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
name: AIS Trail
provenance_date: '2026-11-09'
provider_name: AIS Trail
provider_slug: aistrail-com
slug: aistrail-com-ai-preferences
source_date: '2026-11-09'
source_filename: aistrail-com-ai-preferences.yml
source_heading: AI Preferences
source_page: https://aistrail.com/legal/terms/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: AIS Trail\naid: aistrail-com\nurl: https://aistrail.com/legal/terms/\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: allowed\n  text: The MCP server lets AI assistants use the Service as a tool.\nagent_onboarding:\n  stance: prohibited\n  text: create accounts by automated means or scrape the dashboard, the live map or the coverage map;\nagent_actions:\n  stance: prohibited\n  text: circumvent or probe the limits, authentication or security of the Service, scan it for vulnerabilities without\n    our written permission,\
  \ or send traffic meant to overload it;\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://aistrail.com\n"
source_yaml_url: https://artifacts.apis.io/aistrail-com/ai-preferences/aistrail-com-ai-preferences.yml
stated_fields:
- ai_use
- agent_onboarding
- agent_actions
summary_line: 3 quoted statements, read from AIS Trail's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Maritime
- AIS
- Data
- Real-Time
---
