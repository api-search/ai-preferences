---
api_specs:
- filename: appendix-com-api-reference-openapi-generated.yml
  format: yaml
  label: Appendix api reference API
  slug: api-reference-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/appendix-com/openapi/_ae-authored/appendix-com-api-reference-openapi-generated.yml
- filename: appendix-com-core-openapi-generated.yml
  format: yaml
  label: Appendix core API
  slug: core-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/appendix-com/openapi/_ae-authored/appendix-com-core-openapi-generated.yml
- filename: appendix-com-prescribing-openapi-generated.yml
  format: yaml
  label: Appendix Prescribing API Overview API
  slug: prescribing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/appendix-com/openapi/_ae-authored/appendix-com-prescribing-openapi-generated.yml
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: the use of any software, program, process, device, application, or routine (including, by way of example only, robots, scrapers, spiders, viruses, spyware and malware) to monitor, copy, disrupt, damage, injure, interfere with or impermissibly access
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
    llms_txt_url: https://appendix.com/llms.txt
    x-probed: https://appendix.com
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
name: Appendix
provenance_date: '2026-11-09'
provider_name: Appendix
provider_slug: appendix-com
slug: appendix-com-ai-preferences
source_date: '2026-11-09'
source_filename: appendix-com-ai-preferences.yml
source_heading: AI Preferences
source_page: https://appendix.com/terms-of-service
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Appendix\naid: appendix-com\nurl: https://appendix.com/terms-of-service\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: the use of any software, program, process, device, application, or routine (including, by way of example\n    only, robots, scrapers, spiders, viruses, spyware and malware) to monitor, copy, disrupt, damage, injure, interfere\n    with or impermissibly access\nagent_purchases:\n\
  \  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://appendix.com/llms.txt\n  x-probed: https://appendix.com\n"
source_yaml_url: https://artifacts.apis.io/appendix-com/ai-preferences/appendix-com-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from Appendix's own page on 2026-11-09.
synthetic: false
tags:
- Healthcare
- Artificial Intelligence
- Telehealth
- Physician Review
---
