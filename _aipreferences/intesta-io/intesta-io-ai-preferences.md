---
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: allowed
    text: Public passports may be read, quoted and used by people and software, including AI agents, in accordance with the published agent guide.
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: allowed
    text: The ask endpoint uses selected passport facts as its source context.
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: https://intesta.io/llms.txt
    x-probed: https://intesta.io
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
name: intesta-io
provenance_date: '2026-11-09'
provider_name: intesta-io
provider_slug: intesta-io
slug: intesta-io-ai-preferences
source_date: '2026-11-09'
source_filename: intesta-io-ai-preferences.yml
source_heading: AI Preferences
source_page: https://intesta.io/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: intesta-io\naid: intesta-io\nurl: https://intesta.io/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: allowed\n  text: The ask endpoint uses selected passport facts as its source context.\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: allowed\n  text: Public passports may be read, quoted and used by people and software, including AI agents, in accordance\n    with the published agent guide.\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n \
  \ content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://intesta.io/llms.txt\n  x-probed: https://intesta.io\n"
source_yaml_url: https://artifacts.apis.io/intesta-io/ai-preferences/intesta-io-ai-preferences.yml
stated_fields:
- ai_use
- agent_actions
summary_line: 2 quoted statements, read from intesta-io's own page on 2026-11-09.
synthetic: false
tags:
- Company
---
