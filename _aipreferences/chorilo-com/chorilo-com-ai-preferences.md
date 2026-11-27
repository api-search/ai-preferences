---
api_specs:
- filename: chorilo-com-openapi-generated.yml
  format: yaml
  label: Chorilo API
  slug: chorilo-com-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/chorilo-com/openapi/_ae-authored/chorilo-com-openapi-generated.yml
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: Dazu gehört insbesondere das Beobachten, Untersuchen, Rückbauen oder Testen der Funktionsweise von Chorilo im Sinne von § 3 Abs. 1 Nr. 2 lit. b GeschGehG.
  agent_onboarding:
    stance: prohibited
    text: Unternehmen und Personen, die selbst Software für die Verwaltung, Organisation oder das Üben von Chören, Ensembles oder Vereinen anbieten oder entwickeln, sowie deren Inhaber, Geschäftsführer, Mitarbeiter und Beauftragte dürfen kein Konto anlegen und Chorilo nicht nutzen.
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: unstated
    text: null
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: true
    llms_txt_url: https://chorilo.com/llms.txt
    x-probed: https://chorilo.com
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
name: Chorilo
provenance_date: '2026-11-09'
provider_name: Chorilo
provider_slug: chorilo-com
slug: chorilo-com-ai-preferences
source_date: '2026-11-09'
source_filename: chorilo-com-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.chorilo.com/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Chorilo\naid: chorilo-com\nurl: https://www.chorilo.com/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: prohibited\n  text: Unternehmen und Personen, die selbst Software für die Verwaltung, Organisation oder das Üben von Chören,\n    Ensembles oder Vereinen anbieten oder entwickeln, sowie deren Inhaber, Geschäftsführer, Mitarbeiter und Beauftragte\n    dürfen kein Konto anlegen und Chorilo nicht nutzen.\nagent_actions:\n  stance: prohibited\n  text: Dazu gehört\
  \ insbesondere das Beobachten, Untersuchen, Rückbauen oder Testen der Funktionsweise von Chorilo\n    im Sinne von § 3 Abs. 1 Nr. 2 lit. b GeschGehG.\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: true\n  ai_txt_url: null\n  llms_txt_url: https://chorilo.com/llms.txt\n  x-probed: https://chorilo.com\n"
source_yaml_url: https://artifacts.apis.io/chorilo-com/ai-preferences/chorilo-com-ai-preferences.yml
stated_fields:
- agent_onboarding
- agent_actions
summary_line: 2 quoted statements, read from Chorilo's own page on 2026-11-09.
synthetic: false
tags:
- Choir Management
- Sheet Music
- Event Planning
- Finance
- Membership
- Collaboration
- GDPR
- Mobile App
---
