# Marine SQDC V5

Marine Services Department SQDC dashboard prototype.

KPIs:
- Safety: marine incidents
- Quality: pilot on board on time (%)
- Delivery: marine craft availability (%)
- Cost: marine craft fuel consumption (litres per vessel call)

Deploy as a Vercel project (Framework Preset: Other). The dashboard runs with illustrative sample data and stores records locally in each browser. It does not implement a central database, production user authentication, or authenticated management approval. Its AI API requires server-side configuration and organisational authorization before sending operational information to an external provider.

Environment variables for optional AI:
- `OPENAI_API_KEY`: server-side key (never commit)
- `OPENAI_MODEL`: optional model
- `SQDC_ACCESS_CODE`: strong access code for prototype only (not production identity management)
- `AI_ENABLED`: `true`

Do not use real sensitive operational data on this public repository. Restrict site access and implement production authentication/rate limiting before enabling live AI. Export existing browser data before changing origins.
