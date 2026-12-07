# SAFER M02 - Context and Preference Understanding Model

## Model Details
- **Model Architecture**: Google FLAN-T5 Small (Fine-tuned)
- **Task**: Conversion of natural language travel requests into structured, schema-compliant routing requirements.
- **Inputs**: User travel requests concatenated with active UI/System travel contexts and prior dialog history.
- **Outputs**: Parsed preferences, intents, and constraints matching the SCND v0.1 JSON schema.

## Intended Use
- Context-aware personal assistant routing and navigation preference learning.
