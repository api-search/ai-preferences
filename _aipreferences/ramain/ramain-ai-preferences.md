---
claim_count: 3
description: ''
doc:
  agent_actions:
    stance: conditional
    text: The Service does not independently send, post, file, or execute any action without your affirmative step.
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: conditional
    text: Certain features may require cloud-based AI inference. When you intentionally activate such a feature (typically by pressing a designated hotkey), limited snippets of User Content may be transmitted securely to third-party cloud inference providers
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: null
    x-probed: https://ramain.ai
  train_ai:
    stance: prohibited
    text: This license does not permit RamAIn to sell User Content, use it for advertising, or use it to train general-purpose models deployed for other users.
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: RamAIn
provenance_date: '2026-11-10'
provider_name: RamAIn
provider_slug: ramain
slug: ramain-ai-preferences
source_date: '2026-11-10'
source_filename: ramain-ai-preferences.yml
source_heading: AI Preferences
source_page: https://ramain.ai/terms/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: RamAIn\naid: ramain\nurl: https://ramain.ai/terms/\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: This license does not permit RamAIn to sell User Content, use it for advertising, or use it to train general-purpose\n    models deployed for other users.\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: conditional\n  text: Certain features may require cloud-based AI inference. When you intentionally activate such a feature (typically\n    by pressing a designated hotkey), limited snippets of User Content may be transmitted securely to third-party\n    cloud inference\
  \ providers\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: conditional\n  text: The Service does not independently send, post, file, or execute any action without your affirmative step.\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://ramain.ai\n"
source_yaml_url: https://artifacts.apis.io/ramain/ai-preferences/ramain-ai-preferences.yml
stated_fields:
- train_ai
- ai_use
- agent_actions
summary_line: 3 quoted statements, read from RamAIn's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Artificial Intelligence
- AI Agents
- Automation
- RPA
- Computer Use
- Workflow Automation
- UI Automation
---
