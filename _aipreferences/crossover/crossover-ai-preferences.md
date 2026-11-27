---
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: Use any automated means to access these Services or collect any information from the Services (including, without limitation, robots, spiders, scripts, or other automatic devices or programs);
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: prohibited
    text: you may not use any information for the purpose of providing solutions, answers, materials, or information learned from engaging with the Services, to assist Candidates as they apply for and are evaluated for Roles offered through the Services
  signals:
    ai_txt_url: null
    aipref_header: null
    content_signals: null
    llms_txt_url: null
    x-probed: https://crossoverhealth.com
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
name: Crossover
provenance_date: '2026-11-09'
provider_name: Crossover
provider_slug: crossover
slug: crossover-ai-preferences
source_date: '2026-11-09'
source_filename: crossover-ai-preferences.yml
source_heading: AI Preferences
source_page: https://ed.crossover.com/website-terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Crossover\naid: crossover\nurl: https://ed.crossover.com/website-terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: prohibited\n  text: you may not use any information for the purpose of providing solutions, answers, materials, or information\n    learned from engaging with the Services, to assist Candidates as they apply for and are evaluated for Roles\n    offered through the Services\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: Use any automated means to access\
  \ these Services or collect any information from the Services (including,\n    without limitation, robots, spiders, scripts, or other automatic devices or programs);\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: null\n  content_signals: null\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://crossoverhealth.com\n"
source_yaml_url: https://artifacts.apis.io/crossover/ai-preferences/crossover-ai-preferences.yml
stated_fields:
- ai_use
- agent_actions
summary_line: 2 quoted statements, read from Crossover's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Recruiting
- Remote Work
- Artificial Intelligence
- Talent Marketplace
---
