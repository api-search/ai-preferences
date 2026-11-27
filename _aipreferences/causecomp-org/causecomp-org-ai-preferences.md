---
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: conditional
    text: Scrape, crawl, or use automated tools to extract data from the Service, except through the documented CauseComp API or a supported AI-assistant connector
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: allowed
    text: Professional-plan subscribers can also access benchmarks programmatically, through the CauseComp API and through supported AI-assistant connectors
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: https://www.causecomp.org/llms.txt
    x-probed: https://www.causecomp.org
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
name: CauseComp
provenance_date: '2026-11-09'
provider_name: CauseComp
provider_slug: causecomp-org
slug: causecomp-org-ai-preferences
source_date: '2026-11-09'
source_filename: causecomp-org-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.causecomp.org/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: CauseComp\naid: causecomp-org\nurl: https://www.causecomp.org/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: allowed\n  text: Professional-plan subscribers can also access benchmarks programmatically, through the CauseComp API and\n    through supported AI-assistant connectors\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: conditional\n  text: Scrape, crawl, or use automated tools to extract data from the Service, except through the documented CauseComp\n    API or a supported\
  \ AI-assistant connector\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://www.causecomp.org/llms.txt\n  x-probed: https://www.causecomp.org\n"
source_yaml_url: https://artifacts.apis.io/causecomp-org/ai-preferences/causecomp-org-ai-preferences.yml
stated_fields:
- ai_use
- agent_actions
summary_line: 2 quoted statements, read from CauseComp's own page on 2026-11-09.
synthetic: false
tags:
- Non-Profit
- Compensation
- Benchmarks
- Data
- Transparency
---
