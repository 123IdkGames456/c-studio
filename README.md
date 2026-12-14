# C-Studio

Modular GitHub Pages starter for learning C# and Unity scripting.

## Publish
In GitHub, open Settings → Pages → Deploy from a branch, choose main and /(root).

## Files
- index.html: application shell
- assets/css/styles.css: responsive visual system
- assets/js/data.js: curriculum, lesson content, exams, projects and code reference entries
- assets/js/store.js: local progress, editor files and notes
- assets/js/editor.js: CodeMirror C# editor and variable-aware completion
- assets/js/app.js: navigation, lessons, quizzes and library UI

## Add curriculum content
Add a topic or lesson object in data.js. Keep lesson IDs stable so saved progress remains connected. Content and app logic are separate. For a 1,000+ pack library, split the data into separate JSON files and load packs on demand rather than loading every lesson at once.

## Editor behaviour
CodeMirror 5 is loaded from a CDN. It provides C#-style syntax highlighting, line numbers, bracket matching and indentation. Completion scans variable and field declarations in the current file. If the code declares Bob, typing B suggests Bob. Tab accepts the selected completion when the menu is open; otherwise it indents.

## Honest limitations
This is a front-end starter, not a finished online compiler. Run checks performs lightweight structural checks only; it is not Roslyn and does not execute C# code. Unity concepts are taught and referenced, but this is not the Unity engine or a full Inspector/runtime simulation. Progress and notes are stored in this browser's local storage. Clearing browser data can remove them.

A future version can add a Roslyn language service, secure isolated execution, real multi-file project diagnostics, deeper Unity Inspector simulation, accounts/sync and spaced-repetition scheduling.
