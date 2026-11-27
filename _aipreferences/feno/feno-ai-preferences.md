---
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: unstated
    text: null
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: conditional
    text: This combined dataset is processed through Feno's proprietary AI model (the "Fenome Intelligence Platform") to generate personalized oral and systemic health insights.
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: https://feno.co/llms.txt
    x-probed: https://feno.co
  train_ai:
    stance: conditional
    text: Your de-identified and aggregated data being used to train, improve, and refine Feno's AI models and algorithms. Feno will not use individually identifiable data for AI training without your separate, explicit consent.
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Feno
provenance_date: '2026-11-09'
provider_name: Feno
provider_slug: feno
slug: feno-ai-preferences
source_date: '2026-11-09'
source_filename: feno-ai-preferences.yml
source_heading: AI Preferences
source_page: https://feno.co/pages/terms-of-use
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Feno\naid: feno\nurl: https://feno.co/pages/terms-of-use\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: conditional\n  text: Your de-identified and aggregated data being used to train, improve, and refine Feno's AI models and algorithms.\n    Feno will not use individually identifiable data for AI training without your separate, explicit consent.\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: conditional\n  text: This combined dataset is processed through Feno's proprietary AI model (the \"Fenome Intelligence Platform\")\n    to generate personalized oral and systemic health insights.\n\
  agent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: unstated\n  text: null\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://feno.co/llms.txt\n  x-probed: https://feno.co\n"
source_yaml_url: https://artifacts.apis.io/feno/ai-preferences/feno-ai-preferences.yml
stated_fields:
- train_ai
- ai_use
summary_line: 2 quoted statements, read from Feno's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Oral Care
- Health Tech
- Smartbrush
- Artificial Intelligence
- Consumer Electronics
---
