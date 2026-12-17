---
{
  "title": "Nullability",
  "order": 13,
  "group": "Quizzes",
  "navSection": "Quizzes",
  "difficulty": "Intermediate",
  "description": "Trace safe calls, fallbacks, and type refinements.",
  "questions": [
    {
      "kind": "text",
      "prompt": "What does this print? Enter the text without quotes.",
      "code": "fix name: Text? = null\nsayLine(name ?? \"Guest\")",
      "answer": [
        "Guest"
      ],
      "explanation": "The left side is null, so ?? uses the fallback Guest."
    },
    {
      "kind": "single",
      "prompt": "When does loadName() run in this expression?",
      "code": "name ?? loadName()",
      "options": [
        "Every time the expression runs",
        "Only when name is null",
        "Only when name is present"
      ],
      "answer": [
        1
      ],
      "explanation": "The fallback is evaluated only if the left side is null."
    },
    {
      "kind": "multiple",
      "prompt": "Which expressions can return null as part of their normal behavior, given names is a nullable List<Text>?",
      "options": [
        "names?[0]",
        "names?[0] ?? \"Guest\"",
        "names!!",
        "value as? Text"
      ],
      "answer": [
        0,
        3
      ],
      "explanation": "Safe indexing returns null for a null receiver, and as? returns null for an incompatible value. The fallback supplies text and !! throws on null."
    },
    {
      "kind": "single",
      "prompt": "Why can candidate.upper() be called in this branch?",
      "code": "fix candidate = name\nif (candidate != null) {\n    sayLine(candidate.upper())\n}",
      "options": [
        "All Text methods accept a null receiver",
        "The null check refines the stable binding in that branch",
        "upper() converts null to an empty string"
      ],
      "answer": [
        1
      ],
      "explanation": "The compiler can use the null check to refine the type of the fix binding within that branch."
    }
  ]
}
---

Read more about [safe access and refined types](/docs/language/values/).
