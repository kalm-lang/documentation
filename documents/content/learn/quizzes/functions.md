---
{
  "title": "Functions and calls",
  "order": 14,
  "group": "Quizzes",
  "navSection": "Quizzes",
  "difficulty": "Intermediate",
  "description": "Read signatures, default arguments, and expression bodies.",
  "questions": [
    {
      "kind": "single",
      "prompt": "What does label() return when called without an argument?",
      "code": "fun label(name: Text = \"Guest\") -> Text = name",
      "options": [
        "An empty string",
        "Guest",
        "null"
      ],
      "answer": [
        1
      ],
      "explanation": "An omitted argument uses the default expression from the signature."
    },
    {
      "kind": "text",
      "prompt": "Fill in the two tokens before the function name. The function should be public.",
      "code": "___ ___ double(n: int) -> int = n * 2",
      "answer": [
        "pub fun"
      ],
      "explanation": "pub sets public visibility, and fun declares the function."
    },
    {
      "kind": "multiple",
      "prompt": "Which parts appear in this function declaration?",
      "code": "fun double(n: int) -> int = n * 2",
      "options": [
        "A parameter named n",
        "An explicit return type",
        "A default argument",
        "An expression body"
      ],
      "answer": [
        0,
        1,
        3
      ],
      "explanation": "The parameter is n, the return type follows ->, and the expression body follows =."
    },
    {
      "kind": "single",
      "prompt": "Does this Kalm function need an explicit return type?",
      "code": "pub fun announce() {\n    sayLine(\"Ready\")\n}",
      "options": [
        "Yes, every public function needs -> void",
        "No, it returns no value",
        "Yes, it must say -> Text"
      ],
      "answer": [
        1
      ],
      "explanation": "A function that returns no value can omit the return type. Printing text does not return it."
    }
  ]
}
---

Read more about [functions](/docs/language/functions/).
