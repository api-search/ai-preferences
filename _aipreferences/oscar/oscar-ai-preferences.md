---
claim_count: 3
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: “Crawls,” “scrapes,” or “spiders” any page, data, or portion of or relating to the Services or Content (through use of manual or automated means);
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
    llms_txt_url: https://www.hioscar.com/llms.txt
    x-probed: https://www.hioscar.com
  train_ai:
    stance: conditional
    text: Oscar may utilize any User Submission (in a de-identified and anonymized form) to train, optimize, ground or otherwise enhance its AI Technology.
  train_genai:
    stance: conditional
    text: Oscar may utilize any User Submission (in a de-identified and anonymized form) to train, optimize, ground or otherwise enhance its AI Technology.
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Oscar
provenance_date: '2026-11-10'
provider_name: Oscar
provider_slug: oscar
slug: oscar-ai-preferences
source_date: '2026-11-10'
source_filename: oscar-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.hioscar.com/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Oscar\naid: oscar\nurl: https://www.hioscar.com/terms\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: conditional\n  text: Oscar may utilize any User Submission (in a de-identified and anonymized form) to train, optimize, ground\n    or otherwise enhance its AI Technology.\ntrain_genai:\n  stance: conditional\n  text: Oscar may utilize any User Submission (in a de-identified and anonymized form) to train, optimize, ground\n    or otherwise enhance its AI Technology.\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text:\
  \ “Crawls,” “scrapes,” or “spiders” any page, data, or portion of or relating to the Services or Content (through\n    use of manual or automated means);\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://www.hioscar.com/llms.txt\n  x-probed: https://www.hioscar.com\n"
source_yaml_url: https://artifacts.apis.io/oscar/ai-preferences/oscar-ai-preferences.yml
stated_fields:
- train_ai
- train_genai
- agent_actions
summary_line: 3 quoted statements, read from Oscar's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Health Insurance
- Healthcare
- Insurance
- Health Tech
- Telehealth
- Medicare Advantage
- Digital Health
---
