---
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: Don't misuse the site - no scraping at scale, probing, or attempting to disrupt it.
  agent_onboarding:
    stance: allowed
    text: Connect over MCP with no account - npx -y @aioproductoscom/mcp@latest starts a read-only session against a seeded demo workspace.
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
    llms_txt_url: https://aioproductos.com/llms.txt
    x-probed: https://aioproductos.com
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
name: aioproductos-com
provenance_date: '2026-11-09'
provider_name: aioproductos-com
provider_slug: aioproductos-com
slug: aioproductos-com-ai-preferences
source_date: '2026-11-09'
source_filename: aioproductos-com-ai-preferences.yml
source_heading: AI Preferences
source_page: https://aioproductos.com/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: aioproductos-com\naid: aioproductos-com\nurl: https://aioproductos.com/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: allowed\n  text: Connect over MCP with no account - npx -y @aioproductoscom/mcp@latest starts a read-only session against\n    a seeded demo workspace.\nagent_actions:\n  stance: prohibited\n  text: Don't misuse the site - no scraping at scale, probing, or attempting to disrupt it.\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n\
  \  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://aioproductos.com/llms.txt\n  x-probed: https://aioproductos.com\n"
source_yaml_url: https://artifacts.apis.io/aioproductos-com/ai-preferences/aioproductos-com-ai-preferences.yml
stated_fields:
- agent_onboarding
- agent_actions
summary_line: 2 quoted statements, read from aioproductos-com's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Artificial Intelligence
- Platform
- Startups
- Tools
---
