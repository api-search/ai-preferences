---
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: conditional
    text: copy, scrape, crawl, harvest or systematically download content or data from the Service by automated means, except through the API within the limits of your plan
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: allowed
    text: Answers are generated from AiSeek's verified content by the model you chose.
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: https://aiseek.dev/llms.txt
    x-probed: https://aiseek.dev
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
name: AiSeek
provenance_date: '2026-11-09'
provider_name: AiSeek
provider_slug: aiseek-dev
slug: aiseek-dev-ai-preferences
source_date: '2026-11-09'
source_filename: aiseek-dev-ai-preferences.yml
source_heading: AI Preferences
source_page: https://aiseek.dev/en/legal/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: AiSeek\naid: aiseek-dev\nurl: https://aiseek.dev/en/legal/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: allowed\n  text: Answers are generated from AiSeek's verified content by the model you chose.\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: conditional\n  text: copy, scrape, crawl, harvest or systematically download content or data from the Service by automated means,\n    except through the API within the limits of your plan\nagent_purchases:\n  stance: unstated\n  text:\
  \ null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://aiseek.dev/llms.txt\n  x-probed: https://aiseek.dev\n"
source_yaml_url: https://artifacts.apis.io/aiseek-dev/ai-preferences/aiseek-dev-ai-preferences.yml
stated_fields:
- ai_use
- agent_actions
summary_line: 2 quoted statements, read from AiSeek's own page on 2026-11-09.
synthetic: false
tags:
- Data
- Finance
- Analytics
- Dashboards
- Markets
---
