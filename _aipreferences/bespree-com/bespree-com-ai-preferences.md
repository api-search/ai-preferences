---
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: conditional
    text: Connected assistants can create, read, edit, copy, restore and export resumes within the access you approve.
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: conditional
    text: AI features are opt-in and can be disabled anytime in Settings.
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: https://bespree.com/llms.txt
    x-probed: https://bespree.com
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
name: Bespree
provenance_date: '2026-11-09'
provider_name: Bespree
provider_slug: bespree-com
slug: bespree-com-ai-preferences
source_date: '2026-11-09'
source_filename: bespree-com-ai-preferences.yml
source_heading: AI Preferences
source_page: https://bespree.com/terms-of-service
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Bespree\naid: bespree-com\nurl: https://bespree.com/terms-of-service\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: conditional\n  text: AI features are opt-in and can be disabled anytime in Settings.\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: conditional\n  text: Connected assistants can create, read, edit, copy, restore and export resumes within the access you approve.\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n\
  \  ai_txt_url: null\n  llms_txt_url: https://bespree.com/llms.txt\n  x-probed: https://bespree.com\n"
source_yaml_url: https://artifacts.apis.io/bespree-com/ai-preferences/bespree-com-ai-preferences.yml
stated_fields:
- ai_use
- agent_actions
summary_line: 2 quoted statements, read from Bespree's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Artificial Intelligence
- Job Search
- Resume Builder
- Cover Letter
---
