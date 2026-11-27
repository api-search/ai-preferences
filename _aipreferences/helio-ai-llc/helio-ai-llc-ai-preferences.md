---
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: Further, access to the Platform or the part thereof via automatized process (including, bots) is strictly forbidden;
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: allowed
    text: For the purposes of automatizing certain information, the Platform uses AI that is being used for the purposes of (i) retrieving important data from the CV; (ii) determining compatibility between the Candidate and the Job Opening.
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: null
    x-probed: https://helio-ai.com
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
name: Helio AI
provenance_date: '2026-11-09'
provider_name: Helio AI
provider_slug: helio-ai-llc
slug: helio-ai-llc-ai-preferences
source_date: '2026-11-09'
source_filename: helio-ai-llc-ai-preferences.yml
source_heading: AI Preferences
source_page: https://helio-ai.com/terms-of-service
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Helio AI\naid: helio-ai-llc\nurl: https://helio-ai.com/terms-of-service\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: allowed\n  text: For the purposes of automatizing certain information, the Platform uses AI that is being used for the purposes\n    of (i) retrieving important data from the CV; (ii) determining compatibility between the Candidate and the Job\n    Opening.\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: Further, access to the Platform or the part\
  \ thereof via automatized process (including, bots) is strictly\n    forbidden;\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://helio-ai.com\n"
source_yaml_url: https://artifacts.apis.io/helio-ai-llc/ai-preferences/helio-ai-llc-ai-preferences.yml
stated_fields:
- ai_use
- agent_actions
summary_line: 2 quoted statements, read from Helio AI's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Recruiting
- Applicant Tracking
- Human Resources
- Artificial Intelligence
- Talent Acquisition
- Software-as-a-Service
---
