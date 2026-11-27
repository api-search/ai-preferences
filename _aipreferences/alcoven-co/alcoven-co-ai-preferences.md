---
claim_count: 4
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: spread malware, probe or test Alcoven’s security, scrape it, overload it, or reach data you have no access to
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: allowed
    text: send what you ask for to a model or a web search
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: null
    x-probed: https://alcoven.co
  train_ai:
    stance: prohibited
    text: We don’t train models on your content, sell it or use it for advertising.
  train_genai:
    stance: prohibited
    text: We don’t train models on your content, sell it or use it for advertising.
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Alcoven
provenance_date: '2026-11-09'
provider_name: Alcoven
provider_slug: alcoven-co
slug: alcoven-co-ai-preferences
source_date: '2026-11-09'
source_filename: alcoven-co-ai-preferences.yml
source_heading: AI Preferences
source_page: https://alcoven.co/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Alcoven\naid: alcoven-co\nurl: https://alcoven.co/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: We don’t train models on your content, sell it or use it for advertising.\ntrain_genai:\n  stance: prohibited\n  text: We don’t train models on your content, sell it or use it for advertising.\nai_use:\n  stance: allowed\n  text: send what you ask for to a model or a web search\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: spread malware, probe or test Alcoven’s security, scrape it, overload it, or reach data you have no access\n\
  \    to\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://alcoven.co\n"
source_yaml_url: https://artifacts.apis.io/alcoven-co/ai-preferences/alcoven-co-ai-preferences.yml
stated_fields:
- train_ai
- train_genai
- ai_use
- agent_actions
summary_line: 4 quoted statements, read from Alcoven's own page on 2026-11-09.
synthetic: false
tags:
- AI Collaboration
- Project Management
- Team Collaboration
- Productivity
- ChatGPT
- Claude
---
