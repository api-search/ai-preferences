---
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: conditional
    text: engage in unauthorized spidering, scraping, or harvesting of content or information, or use any other unauthorized automated means to compile information.
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: allowed
    text: AI Requests processed through the proxy are transmitted to and processed by the selected third-party AI provider as described in the Privacy Policy.
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: https://appwizzy.com/llms.txt
    x-probed: https://appwizzy.com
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
name: AppWizzy
provenance_date: '2026-11-09'
provider_name: AppWizzy
provider_slug: appwizzy-com
slug: appwizzy-com-ai-preferences
source_date: '2026-11-09'
source_filename: appwizzy-com-ai-preferences.yml
source_heading: AI Preferences
source_page: https://appwizzy.com/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: AppWizzy\naid: appwizzy-com\nurl: https://appwizzy.com/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: allowed\n  text: AI Requests processed through the proxy are transmitted to and processed by the selected third-party AI\n    provider as described in the Privacy Policy.\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: conditional\n  text: engage in unauthorized spidering, scraping, or harvesting of content or information, or use any other unauthorized\n    automated means to compile\
  \ information.\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://appwizzy.com/llms.txt\n  x-probed: https://appwizzy.com\n"
source_yaml_url: https://artifacts.apis.io/appwizzy-com/ai-preferences/appwizzy-com-ai-preferences.yml
stated_fields:
- ai_use
- agent_actions
summary_line: 2 quoted statements, read from AppWizzy's own page on 2026-11-09.
synthetic: false
tags:
- Platform
- Artificial Intelligence
- Software-as-a-Service
- Development
- Low-Code
---
