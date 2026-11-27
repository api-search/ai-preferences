---
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: You also agree not to use any “page-scrape” or other automatic device, algorithm, or program, or any similar manual process, to access, copy, or monitor any portion of this Site or the materials on this Site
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
    llms_txt_url: null
    x-probed: https://www.dupont.com
  train_ai:
    stance: conditional
    text: Use of Site content, in whole or in part, to train or develop artificial intelligence or machine learning models without DuPont’s prior written consent is prohibited.
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: DuPont
provenance_date: '2026-11-09'
provider_name: DuPont
provider_slug: dupont
slug: dupont-ai-preferences
source_date: '2026-11-09'
source_filename: dupont-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.dupont.com/legal-notices-and-terms-of-use.html
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: DuPont\naid: dupont\nurl: https://www.dupont.com/legal-notices-and-terms-of-use.html\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: conditional\n  text: Use of Site content, in whole or in part, to train or develop artificial intelligence or machine learning\n    models without DuPont’s prior written consent is prohibited.\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: You also agree not to use any “page-scrape” or other automatic device, algorithm, or program, or\
  \ any similar\n    manual process, to access, copy, or monitor any portion of this Site or the materials on this Site\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://www.dupont.com\n"
source_yaml_url: https://artifacts.apis.io/dupont/ai-preferences/dupont-ai-preferences.yml
stated_fields:
- train_ai
- agent_actions
summary_line: 2 quoted statements, read from DuPont's own page on 2026-11-09.
synthetic: false
tags:
- Fortune 500
- Industrial
- Materials Science
- Chemicals
- Manufacturing
---
