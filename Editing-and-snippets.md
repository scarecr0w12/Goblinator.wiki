# Editing and snippets

Edit Lua, FrameXML, and TOC directly in the Monaco editor. Source edits update Live View from the current buffer. Save when you want the edit on disk. Use the editor's Undo history for layout edits or approved changes.

Select a function or code block in the editor and choose **Save Selection as Snippet** from the editor context menu or the command palette. Open **Snippets** from Live View to search, favorite, edit, or insert saved blocks. The library is stored in the local desktop profile. Inserting uses the active editor selection or caret and can be undone.

Press **Ctrl+Space** for suggestions. Lua completions include nearby declarations in the current file, common WoW APIs and events, and saved snippets. FrameXML and TOC have their own tag, attribute, and metadata suggestions. [Monaco completion API](https://microsoft.github.io/monaco-editor/typedoc/interfaces/editor_editor_api.languages.CompletionItemProvider.html)

## Save a reusable fragment

In a Lua file, select a small block such as `print("Quest checklist opened")`. Right-click and choose **Save Selection as Snippet**. Give it a recognisable name, then open **Snippets** from Live View and search for it. Place the caret in a scratch Lua file and insert the saved snippet.

[Wiki home](https://github.com/scarecr0w12/Goblinator/wiki/Home)
