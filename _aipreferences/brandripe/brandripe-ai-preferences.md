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
    stance: allowed
    text: Our Services may include access to or integration with third-party tools, including AI services, that we do not monitor or control.
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: null
    x-probed: https://brandripe.com
  train_ai:
    stance: allowed
    text: we may use third-party AI tools, including but not limited to ChatGPT, to process and train on your data to produce visuals or other deliverables on your behalf.
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Brandripe
provenance_date: '2026-11-09'
provider_name: Brandripe
provider_slug: brandripe
slug: brandripe-ai-preferences
source_date: '2026-11-09'
source_filename: brandripe-ai-preferences.yml
source_heading: AI Preferences
source_page: https://brandripe.com/terms-and-conditions
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Brandripe\naid: brandripe\nurl: https://brandripe.com/terms-and-conditions\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: allowed\n  text: we may use third-party AI tools, including but not limited to ChatGPT, to process and train on your data\n    to produce visuals or other deliverables on your behalf.\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: allowed\n  text: Our Services may include access to or integration with third-party tools, including AI services, that we\n    do not monitor or control.\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: unstated\n\
  \  text: null\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://brandripe.com\n"
source_yaml_url: https://artifacts.apis.io/brandripe/ai-preferences/brandripe-ai-preferences.yml
stated_fields:
- train_ai
- ai_use
summary_line: 2 quoted statements, read from Brandripe's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Graphic Design
- Creative Services
- Design Subscription
- Branding
- Marketing
- Web Design
- Motion Graphics
---
