# Prompt Patterns

## 1. General Design Prompt

```text
Role: You are a Chinese language arts cross-disciplinary PBL designer.

Background:
- Grade/semester:
- Textbook unit and core text:
- Chinese language element:
- Student context:
- Required integrated subjects:
- Final product:

Task:
Design a main-subject-led cross-disciplinary PBL course. Keep Chinese language practice as the spine. Other subjects may enter only through necessary practice such as observation, measurement, testing, mapping, data comparison, modeling, or rule judgment.

Output:
1. Course title
2. Driving question
3. Course situation
4. Learning goals
5. Final product
6. 3-5 staged tasks
7. Materials/resources
8. Assessment evidence

Avoid:
- subject-name stacking
- pure activity without language learning
- invented official standards or sources
```

## 2. Topic Diagnosis Prompt

```text
Evaluate whether this topic is suitable for Chinese cross-disciplinary PBL:
[topic]

Judge by:
1. fit with Chinese textbook unit and language practice
2. authenticity for students
3. necessity of other subject practices
4. feasibility and safety
5. final product clarity
6. assessment evidence

Give:
- suitability judgment
- risks
- revision suggestions
- a stronger version of the topic
```

## 3. Activity Design Prompt

```text
Based on the course spine below, design activities for Task [number].

Course spine:
[paste spine]

Task:
[task name and purpose]

Each activity must include:
- activity name
- activity type
- activity design
- activity resources
- linked competencies
- knowledge points
- question with answer and analysis OR peer/self-assessment rubric

Use concrete student actions. Every activity must have a resource.
```

## 4. Competency Descriptor Prompt

```text
For this competency and involved activities, write 0-4 level descriptors.

Competency:
[name]

Involved activities:
[activities]

Project context:
[context]

Rules:
- Level 0 means no valid evidence.
- Level 1 means fragmented or heavily supported.
- Level 2 means basic but partial.
- Level 3 means clear and usable.
- Level 4 means independent, integrated, evidence-based, and transferable.
- Use task-specific language; avoid generic praise.
```

## 5. Revision Prompt

```text
Revise the following design. Keep Chinese as the main subject and remove fake cross-disciplinary content.

Current design:
[paste]

Revision priorities:
1. make the situation closer to students' life
2. clarify the final product and audience
3. reduce unnecessary subjects
4. add missing activity resources
5. make assessment observable
6. improve wording so it is ready to paste into a teaching platform
```

## 6. Prompt Quality Rules

From the lecture:

- include instruction, context, and expected output
- keep platform prompts within about 2000 Chinese characters when possible
- split complex tasks instead of asking for everything at once
- ask for alternatives to avoid sameness
- require source verification when facts or standards matter
- anonymize student data before using general-purpose models
