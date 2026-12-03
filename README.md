# AI-Assisted Development Challenge 2025

My solutions to an 11-task course on using AI in software development and QA: prompt engineering, bug fixing, refactoring, writing unit tests and building small apps on the OpenAI API.

Each task folder has the task description and my result. Tasks 6 to 8 include unit tests and test or coverage reports.

## Tasks

| Task | Topic | What I did | Tech |
|---|---|---|---|
| [01](Task%2001) | Database selection | Prompt that reasons through choosing a database for a social platform with millions of users | Prompting |
| [02](Task%2002) | Bug reports | Prompt that turns an informal note ("Logout doesn't work on Safari") into a structured bug ticket | Prompting |
| [03](Task%2003) | Text analysis | Prompt that summarizes text and scores its sentiment as structured JSON | Prompting, JSON |
| [04](Task%2004) | Code review | Prompt that reviews code from three expert viewpoints | Prompting |
| [05](Task%2005) | Feedback analysis | Prompt that classifies product feedback and extracts insights as JSON | Prompting, JSON |
| [06](Task%2006) | **Bug fixing** | Found and fixed 2 bugs in an Enigma machine simulator, wrote a [bug fix report](Task%2006/Fix.md) and 10 unit tests | JavaScript, Node.js |
| [07](Task%2007) | **Refactoring** | Refactored a Sea Battle game to modern JavaScript, documented the [changes](Task%2007/refactoring.md), and wrote 46 unit, integration and performance tests | JavaScript, Node.js |
| [08](Task%2008) | **Validation library** | Built a schema validation library with a fluent API and 18 Jest tests | JavaScript, Jest |
| [09](Task%2009) | Service analyzer | Console app that writes a markdown report on any product or service | Python, OpenAI API |
| [10](Task%2010) | Product search | Console app that searches products in natural language using function calling | Python, OpenAI API |
| [11](Task%2011) | Audio analysis | Console app that transcribes audio, summarizes it and extracts statistics | Python, OpenAI API (Whisper) |

## Running the JavaScript tests

Requires Node.js 18 or newer.

```bash
npm install
npm test
```

Or one task at a time: `npm run test:enigma`, `npm run test:seabattle`, `npm run test:validator`.

## Running the Python apps (tasks 9 to 11)

Requires Python 3.8 or newer and an OpenAI API key.

```bash
cd "Task 09"
pip install -r requirements.txt
cp .env.example .env    # then put your API key in .env
python main.py
```

The `.env` file is ignored by Git, so your key is never committed. Each task's README has the details.
