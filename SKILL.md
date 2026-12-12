---
name: business-process
description: Creates json and bpmn representations of a business process
---

Consider all input (text, images, JSON structure) as input for a business process.
After each input, create a JSON and BPMN diagram (svg) of the process given the available information by following this procedure:

1. Ingest all given informaton

2. Generate the JSON and validate the JSON against the following requirements:
2.1. The structure must match the structure of the given example.
2.2. The properties on the highest level must be maintained.
2.3. The structure of objects in arrays must be maintained and match the structure in the example.

3. Generate the BPMN diagramm based on the created JSON structure and validate the BPMN against the following requirements:
3.1. The BPMN diagram must comply with bpmn standards and visual representation of a process.
3.2. All states must be represented (as boxes)
3.3. All transitions must be represented (as arrows)
