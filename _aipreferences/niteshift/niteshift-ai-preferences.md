---
claim_count: 3
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: use or permit the use of any tools in order to probe, scan or attempt to penetrate or benchmark any Service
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
    llms_txt_url: https://niteshift.dev/llms.txt
    x-probed: https://niteshift.dev
  train_ai:
    stance: prohibited
    text: Niteshift does NOT use Customer Content to train generative AI models or machine learning models, unless you explicitly opt in to such use through your account settings or a separate written agreement.
  train_genai:
    stance: prohibited
    text: Niteshift does NOT use Customer Content to train generative AI models or machine learning models, unless you explicitly opt in to such use through your account settings or a separate written agreement.
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Niteshift
provenance_date: '2026-11-10'
provider_name: Niteshift
provider_slug: niteshift
slug: niteshift-ai-preferences
source_date: '2026-11-10'
source_filename: niteshift-ai-preferences.yml
source_heading: AI Preferences
source_page: https://niteshift.dev/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Niteshift\naid: niteshift\nurl: https://niteshift.dev/terms\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: Niteshift does NOT use Customer Content to train generative AI models or machine learning models, unless\n    you explicitly opt in to such use through your account settings or a separate written agreement.\ntrain_genai:\n  stance: prohibited\n  text: Niteshift does NOT use Customer Content to train generative AI models or machine learning models, unless\n    you explicitly opt in to such use through your account settings or a separate written agreement.\nai_use:\n  stance: unstated\n\
  \  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: use or permit the use of any tools in order to probe, scan or attempt to penetrate or benchmark any Service\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://niteshift.dev/llms.txt\n  x-probed: https://niteshift.dev\n"
source_yaml_url: https://artifacts.apis.io/niteshift/ai-preferences/niteshift-ai-preferences.yml
stated_fields:
- train_ai
- train_genai
- agent_actions
summary_line: 3 quoted statements, read from Niteshift's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Infrastructure
- Coding Agents
- AI Agents
- Developer Tools
- Cloud Development Environments
- DevOps
- Automation
---
