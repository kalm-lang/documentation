---
{
  "title": "Resources and tasks",
  "order": 15,
  "group": "Quizzes",
  "navSection": "Quizzes",
  "difficulty": "Advanced",
  "description": "Reason about cleanup, virtual threads, and where await can run.",
  "questions": [
    {
      "kind": "single",
      "prompt": "A with block acquires first, then second. In which order are they closed?",
      "options": [
        "first, then second",
        "second, then first",
        "The order depends on which one was used last"
      ],
      "answer": [
        1
      ],
      "explanation": "with closes resources in reverse acquisition order."
    },
    {
      "kind": "text",
      "prompt": "Which keyword schedules cleanup for when the current scope exits?",
      "answer": [
        "defer"
      ],
      "explanation": "defer runs its cleanup on scope exit."
    },
    {
      "kind": "multiple",
      "prompt": "Which statements about await are true?",
      "options": [
        "It can be used in an async function",
        "It can be used in a task body",
        "It can be used inside guard lock",
        "It can accept a Java CompletionStage"
      ],
      "answer": [
        0,
        1,
        3
      ],
      "explanation": "await works in async functions and task bodies, including with Java completion stages. A guard prohibits it."
    },
    {
      "kind": "single",
      "prompt": "What kind of JVM thread runs a Kalm task?",
      "options": [
        "The main thread only",
        "A dedicated platform thread created for every task",
        "A virtual thread"
      ],
      "answer": [
        2
      ],
      "explanation": "The Kalm task runtime uses virtual threads."
    }
  ]
}
---

Read more about [resources and concurrency](/docs/language/resources/).
