---
claim_count: 3
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: Except as expressly authorized in writing by ArenaCX, permitted under Section 11.3, or permitted by non-waivable applicable law, you may not use bots, crawlers, spiders, scrapers, automated scripts, browser automation, data-extraction tools, or similar technologies to access, copy, monitor, harvest, extract, download, index, or compile Site Content by automated means.
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: prohibited
    text: (f) provide Site Content as training, retrieval, grounding, or evaluation data for another person’s artificial-intelligence or machine-learning system.
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: null
    x-probed: https://arenacx.com
  train_ai:
    stance: prohibited
    text: 'Without ArenaCX’s prior written permission, you may not use Site Content or data derived from the Sites to: (a) create or populate a competing provider directory'
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: ArenaCX
provenance_date: '2026-11-09'
provider_name: ArenaCX
provider_slug: arenacx
slug: arenacx-ai-preferences
source_date: '2026-11-09'
source_filename: arenacx-ai-preferences.yml
source_heading: AI Preferences
source_page: https://arenacx.com/terms-conditions
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: ArenaCX\naid: arenacx\nurl: https://arenacx.com/terms-conditions\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: 'Without ArenaCX’s prior written permission, you may not use Site Content or data derived from the Sites\n    to: (a) create or populate a competing provider directory'\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: prohibited\n  text: (f) provide Site Content as training, retrieval, grounding, or evaluation data for another person’s artificial-intelligence\n    or machine-learning system.\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n\
  \  stance: prohibited\n  text: Except as expressly authorized in writing by ArenaCX, permitted under Section 11.3, or permitted by non-waivable\n    applicable law, you may not use bots, crawlers, spiders, scrapers, automated scripts, browser automation, data-extraction\n    tools, or similar technologies to access, copy, monitor, harvest, extract, download, index, or compile Site\n    Content by automated means.\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://arenacx.com\n"
source_yaml_url: https://artifacts.apis.io/arenacx/ai-preferences/arenacx-ai-preferences.yml
stated_fields:
- train_ai
- ai_use
- agent_actions
summary_line: 3 quoted statements, read from ArenaCX's own page on 2026-11-09.
synthetic: false
tags:
- Company
- BPO
- Customer Operations
- Platform
- Managed Service
---
