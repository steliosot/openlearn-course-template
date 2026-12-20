# OpenLearn course template

Start with a working course, then replace the examples with your own subject. Instructors organise files in [Units](Units/). GitHub Actions builds the learning path automatically.

## Try the sample

**Reading log lab** is a short Python course with three independent chats and six progress milestones.

| Learning path | What to try |
| --- | --- |
| Unit 1 · First program | Open **Start here**, read the lesson and change the title in a copy of the example. |
| Assignment 1 · Reading log | Open **Assignment brief** and use the starter file to combine two reading sessions. |
| Unit 2 · Lists | Go straight to the lesson and track several days. |

In OpenLearn, click **+**, choose a fresh local folder, then press **⌘O** and select your module key. Check the repository and choose **Import module**. Expand **Materials**, **Exercises** and **Milestones** in the learning path. Your conversations and progress stay on your Mac.

<details>
<summary>Get a preview key for this sample</summary>

Save the following as plain text in `Reading-log.key.yaml` **outside your repository**. For a copy of this template, change `module.repository` to your own public GitHub URL and update the name and branch. Use the key to import the course. The generated `openlearn.yaml` keeps your course compatible with older Mac releases.

```yaml
module:
  name: Reading log lab
  repository: https://github.com/steliosot/openlearn-course-template
  ref: main
provider:
  url: http://127.0.0.1:11434/v1
  token: "ollama"
models:
  - id: "qwen3:4b-instruct"
    name: Qwen3 4B Instruct
    default: true
```

This example contains no paid access or private token. You can read and track progress without a model. For Chat, select a connected provider in OpenLearn or run the listed model in your own local Ollama service.

</details>

## Make your own course

1. Choose **Use this template → Create a new repository** on GitHub. Give your copy a name and make it public for the current Mac importer. You can also use **Code → Download ZIP** and keep the hidden folders when you publish your copy.
2. Replace the sample folders inside `Units/`. Start with just one file such as `Units/10-Introduction/Lesson.md`. A course can cover any subject.
3. Edit the name, one-to-three-letter badge and optional milestones in [.openlearn/course.yaml](.openlearn/course.yaml). Or delete that settings file to use **My course** and default checklists.
4. Push to the default branch. Wait for **Actions → Refresh OpenLearn course** to succeed. Import a key pointing to your repository. For later changes, use **Sync** in OpenLearn.

**Keep private information out of the repository.** Anyone can download the source files, including hidden settings, document metadata and slide notes. Keep model keys, answer keys, student records, submissions and feedback elsewhere.

## Organise a unit

```text
Units/
├── 10-First program/
│   ├── Instructions.md
│   ├── Lesson.md
│   ├── Materials/
│   │   └── Example.py
│   └── Exercises/
│       └── Change the title.md
├── 20-Assignment-Reading log/
│   ├── Instructions.md
│   └── Starter.py
└── 30-Lists/
    └── Lesson.md
```

- **Order** folders with a number and a dash. Numbered folders come first, then unnumbered folders alphabetically. The prefix is left out of the title. Empty folders are skipped.
- **Assignments** start with `Assignment-` after the optional number. They have their own chat and checklist. Keep shorter practice tasks in `Exercises/`. Submission and grading happen outside this template.
- **Instructions** are optional. Put one `Instructions.md`, `.txt`, `.docx` or `.pptx` at the top of a unit. It appears first as **Start here** or **Assignment brief**.
- **Materials** includes loose files and the contents of `Materials/`. **Exercises** follows, then any other named folders. Expand and collapse each group in the learning path. Groups contain the original text files or readable Office copies.
- **Progress** uses the milestones in the optional settings. New folders receive two default milestones. A student’s check marks stay with their unit and the wording of each milestone.

## How OpenLearn identifies units

OpenLearn 0.3.0 and later can read `Units/` directly, even in a text-only repository without a generated index. Keep the builder for Office documents, compatibility with older versions and automatic validation. Earlier versions display each entry as a week and match sessions by its position.

Use a distinct topic name per folder. You can renumber `20-Lists` to `40-Lists` without changing the unit’s identity. Its chat, model, mode, checked milestones and **Added files** stay together. Changing the topic name creates a new identity by default. To rename an existing unit from `20-Lists` to `40-Collections`, keep its original lower-case ID in `.openlearn/course.yaml` and update its milestone key.

```yaml
ids:
  40-Collections: lists
```

Stable IDs are optional. Keep them unique. Store personal edits separately from published materials. A folder rename changes where OpenLearn looks for working copies.

## File support

Use UTF-8 Markdown, plain text, CSV or source code. The [builder](.openlearn/build.py) lists the supported extensions. Hidden files, setup files outside `Units/` and unsupported formats such as PDF stay out of student materials. Check the Actions log for skipped files.

For Word `.docx` and PowerPoint `.pptx`, the builder extracts body or slide text into `OpenLearn-Text/`. Students read those plain-text copies. Images, layout and presenter notes are omitted. Review the text and provide descriptions for important diagrams. Keep originals in `Units/`. The builder replaces generated copies and removes obsolete ones.

Keep the repository ZIP under 32 MiB. The current app accepts up to 100 learning path entries, 256 files, 512 KiB per student text file, 8 MiB of text overall and a 64 KiB index.

<details>
<summary>Build locally or troubleshoot syncing</summary>

The workflow needs GitHub Actions enabled and permission to commit to the default branch. If a branch rule blocks automated commits, build locally with Python 3.11 or later and commit the generated files along with your changes.

```sh
python3 -m venv .venv
.venv/bin/python -m pip install PyYAML==6.0.3
.venv/bin/python .openlearn/build.py
.venv/bin/python .openlearn/build.py --check
```

Edit your source files and optional settings. The builder manages `openlearn.yaml` and `OpenLearn-Text/`. If a sync fails, check the most recent Actions run for an invalid path, duplicate instructions, an unreadable document or a size limit. Pull any automatic updates before your next local edit.

</details>
