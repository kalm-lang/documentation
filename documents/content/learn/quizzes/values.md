---
{
  "title": "Values and bindings",
  "order": 11,
  "group": "Quizzes",
  "navSection": "Quizzes",
  "difficulty": "Beginner",
  "description": "Choose between fix and var, and read a few familiar types.",
  "questions": [
    {
      "kind": "single",
      "prompt": "Which declaration lets you assign a new value to count later?",
      "options": [
        "fix count = 0",
        "var count = 0",
        "pub fun count() -> int = 0"
      ],
      "answer": [
        1
      ],
      "explanation": "var declares a binding that can be reassigned. fix keeps the original binding."
    },
    {
      "kind": "text",
      "prompt": "Which Kalm type maps to Java String? Type its exact name.",
      "answer": [
        "Text"
      ],
      "explanation": "Text maps to java.lang.String on the JVM."
    },
    {
      "kind": "multiple",
      "prompt": "Which of these can be used as generic type arguments in Kalm?",
      "options": [
        "int",
        "Int",
        "Text",
        "boolean"
      ],
      "answer": [
        1,
        2
      ],
      "explanation": "Generic arguments use reference types. Int and Text work here, while int and boolean are JVM primitives."
    },
    {
      "kind": "single",
      "prompt": "Can you assign a new value to total on the second line?",
      "code": "fix total = 3\ntotal = 4",
      "options": [
        "Yes, because both values are integers",
        "No, because total was declared with fix",
        "Yes, because total has no type annotation"
      ],
      "answer": [
        1
      ],
      "explanation": "Type inference does not change whether a binding can be reassigned."
    }
  ]
}
---

Read more about [values and nullability](/docs/language/values/).
