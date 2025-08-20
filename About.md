## Purpose

This Django app provides a flexible framework for collecting structured input (e.g., survey responses, form data) with advanced features like conditional logic, grouping, and validation.

---

## Main Components

### 1. **Models (`models/collection.py`, `models/conditions.py`)**

- **Measure**: Uniquely identifies a question or data point.
- **CollectionGroup**: Used for grouping instruments for business logic.
- **CollectionRequest**: Represents a data collection event, with limits on inputs per user and globally.
- **CollectionInstrumentType**: Categorizes instruments.
- **CollectionInstrument**: The main entity presenting a `Measure` in a specific context. It links to a request, measure, group, type, and response policy. It also supports ordering, text, help, and suggested responses.
- **ResponsePolicy**: Flags for how responses should be handled (restrict to suggested, allow multiple, required).
- **SuggestedResponse**: Predefined valid answers.
- **BoundSuggestedResponse**: Many-to-many link between instruments and suggested responses.
- **CollectedInput**: Stores user input for a measure via an instrument, with metadata.
- **Condition**: Links an instrument to a condition group and specifies a data getter (how to fetch data for the condition).
- **ConditionGroup**: Groups conditions/cases with AND/OR/NONE logic.
- **Case**: Defines a single matching rule (e.g., must match a value, be greater than, etc.).
```
CollectionRequest (a survey / data collection campaign)
│
├── CollectionInstrument (a specific question in this request)
│   │
│   ├── Measure (the underlying abstract question identity)
│   ├── CollectionGroup (optional grouping: section/segment)
│   ├── CollectionInstrumentType (question type, e.g. multiple choice, text)
│   ├── ResponsePolicy (rules: required, multiple, restrict)
│   └── SuggestedResponse (valid choices, via BoundSuggestedResponse)
│
├── CollectedInput (a user’s answer to one instrument)
│   │
│   ├── user (who answered)
│   ├── instrument → CollectionInstrument
│   └── data (the actual answer value)
│
└── Global Limits
    ├── max_instrument_inputs_per_user
    └── max_instrument_inputs
```
---

### 2. **Collectors (`collection/collectors.py`)**

- **BaseCollector**: Abstract class with logic for managing instruments, inputs, cleaning, storing, and conditional checks.
- **Collector**: Default implementation for standard workflows.
- **BaseAPICollector**: For API-based collection.

Collectors:
- Determine which instruments are active/required.
- Validate and clean input data.
- Store and retrieve collected inputs.
- Handle conditional logic for enabling/disabling instruments.

Collectors are the heart of the data collection logic. You can extend them for custom workflows:

Custom Collector Example
```
from django_input_collection.collection.collectors import BaseCollector

class MyCustomCollector(BaseCollector):
    def clean_data(self, instrument, data):
        # Custom validation/cleaning logic
        if not data:
            raise ValueError("Data is required!")
        return super().clean_data(instrument, data)
```
- You can override methods like get_instruments, is_instrument_allowed, clean_data, or store to implement custom business rules.
- Register your collector and use it in your views or API endpoints.

Note:
Custom collectors are automatically registered when their class is defined and the module is imported. You do not need to instantiate the class for registration—just ensure your collector does not set __noregister__ = True.

---

### 3. **Conditional Logic (`models/conditions.py`, `collection/matchers.py`, `collection/resolvers.py`)**

- **Condition**: Specifies when an instrument is enabled, using a data getter string (e.g., `instrument:123`).
- **ConditionGroup**: Allows grouping of conditions/cases for complex logic.
- **Case**: Implements specific matching logic (e.g., input must match, be greater than, etc.).
- **Matchers**: Functions for each case type (e.g., `all_suggested`, `greater_than`, etc.).
- **Resolvers**: Classes that fetch data for conditions:
  - `InstrumentResolver`: Gets inputs for a referenced instrument.
  - `AttributeResolver`: Traverses attributes to fetch data.
  - `DebugResolver`: Evaluates Python expressions.

---

## How to Use

1. **Setup**
   - Add django_input_collection to `INSTALLED_APPS`.
   - Run migrations.

2. **Define Data Collection**
   - Create `Measure` instances for each question.
   - Group measures with `CollectionGroup`.
   - Create a `CollectionRequest` for each collection event.
   - For each measure, create a `CollectionInstrument` specifying its context, text, help, and response policy.
   - Define `SuggestedResponse` options as needed.
   - Set up `ResponsePolicy` for validation.

3. **Conditional Logic**
   - Use `Condition` to specify when instruments are enabled.
   - Group conditions with `ConditionGroup`.
   - Define `Case` instances for specific rules.

4. **Collect Data**
   - Use a `Collector` to manage the process:
     - Determine active instruments.
     - Validate and clean input.
     - Store results.

5. **Extend**
   - Implement custom collectors, methods, or types.
   - Add new resolvers or matchers.

---

## Example Workflow

- Create a survey: define measures, group them, set up a collection request.
- Configure instruments: create a collection instrument for each question.
- Set up conditions: specify when questions are shown.
- Collect responses: use the collector to present questions and store answers.
- Analyze data: query `CollectedInput` for results.

---

## Confirmation

All details above are confirmed by the actual code in the attached files:
- Models are defined as described, with fields and relationships matching the summary.
- Collectors implement the described logic for managing instruments and inputs.
- Conditions, cases, matchers, and resolvers are implemented as described, supporting complex conditional workflows.

