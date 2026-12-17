---
{
  "title": "Control flow",
  "order": 12,
  "group": "Quizzes",
  "navSection": "Quizzes",
  "difficulty": "Beginner",
  "description": "Follow a loop and predict which branches run.",
  "questions": [
    {
      "kind": "single",
      "prompt": "What does this code print?",
      "code": "var total = 0\nfor number in [2, 3, 4] {\n    total += number\n}\nsayLine(total)",
      "options": [
        "4",
        "7",
        "9"
      ],
      "answer": [
        2
      ],
      "explanation": "The loop adds 2, then 3, then 4 to the running total."
    },
    {
      "kind": "text",
      "prompt": "What keyword skips to the next iteration of a loop?",
      "answer": [
        "next"
      ],
      "explanation": "next skips the remainder of the current iteration."
    },
    {
      "kind": "multiple",
      "prompt": "Which statements about loops are true?",
      "options": [
        "stop exits the current loop",
        "next exits the current loop",
        "while checks its condition before each iteration",
        "for can iterate over a list"
      ],
      "answer": [
        0,
        2,
        3
      ],
      "explanation": "stop leaves the loop, next continues with another iteration, and while checks before entering its body."
    },
    {
      "kind": "single",
      "prompt": "What does this code print?",
      "code": "if (3 < 2) {\n    sayLine(\"up\")\n} else {\n    sayLine(\"down\")\n}",
      "options": [
        "up",
        "down",
        "Both lines"
      ],
      "answer": [
        1
      ],
      "explanation": "The comparison is false, so only the else branch runs."
    }
  ]
}
---

Keep practicing with [loops](/examples/for/) and [loop control](/examples/stop-next/).
