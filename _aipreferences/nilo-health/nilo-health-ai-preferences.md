---
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: employ techniques or use automated or other services designed to misrepresent user activity, such as through the use of bots, botnets, scripts, apps, plug-ins, extensions or other automated means to register accounts, play content or otherwise act in any such manner.
  agent_onboarding:
    stance: prohibited
    text: use of bots, botnets, scripts, apps, plug-ins, extensions or other automated means to register accounts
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
    x-probed: https://nilohealth.com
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
name: Nilo Health
provenance_date: '2026-11-10'
provider_name: Nilo Health
provider_slug: nilo-health
slug: nilo-health-ai-preferences
source_date: '2026-11-10'
source_filename: nilo-health-ai-preferences.yml
source_heading: AI Preferences
source_page: https://app.nilohealth.com/terms-of-use
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Nilo Health\naid: nilo-health\nurl: https://app.nilohealth.com/terms-of-use\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: prohibited\n  text: use of bots, botnets, scripts, apps, plug-ins, extensions or other automated means to register accounts\nagent_actions:\n  stance: prohibited\n  text: employ techniques or use automated or other services designed to misrepresent user activity, such as through\n    the use of bots, botnets, scripts, apps, plug-ins, extensions\
  \ or other automated means to register accounts,\n    play content or otherwise act in any such manner.\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://nilohealth.com\n"
source_yaml_url: https://artifacts.apis.io/nilo-health/ai-preferences/nilo-health-ai-preferences.yml
stated_fields:
- agent_onboarding
- agent_actions
summary_line: 2 quoted statements, read from Nilo Health's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Mental Health
- Health
- Human Resources
- Employee Benefits
- Wellbeing
- Telehealth
- Software-as-a-Service
---
