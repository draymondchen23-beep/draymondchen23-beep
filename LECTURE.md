# Lecture Translator · 课堂翻译

[Open the web app](https://travel-checklist-wechat.dylandong4u.chatgpt.site/lecture-translator) · [Back to Draymond’s profile](https://github.com/draymondchen23-beep)

The project notes are public. You’ll need an account to use the app and an invitation code to register.

## One lecture, from slides to revision

| When | What you can do |
| --- | --- |
| Before class · 课前 | Import a PDF or PPTX so the recognizer can use the course vocabulary. |
| In class · 课中 | Read English with Chinese underneath. Press **1** for a key point, **2** for a question or **3** for an exam topic. |
| After class · 课后 | Revisit the matching slide and notes. Test yourself with flashcards or export a CSV for Anki. |

![A sample lesson on frames of reference, shown in the bilingual caption view](assets/captions.png)

## Development preview · 开发中

- **[Caption lab · 字幕测试](https://github.com/draymondchen23-beep/lecture-translator/tree/codex/draymondchen23-beep/experiments/lecture-audio)** — Seven local test pages compare caption timing, quiet speech and false captions during music. Six providers completed the initial sample set. This experiment is separate from the live app.

- **Lecture vocabulary experiment · 未上线** — A synchronized replay used Apple for fast English drafts and Whisper to double-check terms against the slides. It recovered some missed names, but technical vocabulary and numbers still need review.
  苹果先给出英文草稿，Whisper 再结合课件核对术语。实验找回了部分专名，仍有漏词和数字偏差，尚未上线。

- **Clara** — Ask a question about the lecture, then follow up in the same conversation.
- **Mobile and language settings** — Review on a smaller screen and switch the interface between English and Chinese.
- **Desktop** — The compact caption window has a transparent background. A disconnected stream no longer leaves the recording controls locked.
- **Login and registration** — The forms use less space on short screens. A muted scrollbar appears only when needed.
- **登录与注册** — 窗口较矮时，表单会收紧间距。只有内容放不下时才显示半透明的灰蓝色滚动条。

这些功能已进入开发版，线上体验以实际发布版本为准。

## Release notes · 已发布

### [v96 · Live captions and revision](https://travel-checklist-wechat.dylandong4u.chatgpt.site/lecture-translator) · Mac 0.2.7

- **Slides and revision** — Extract terms from text PDFs locally. Flashcards skip unfinished quotes. Edit a cut-off sentence before retrying. The Explain action separates the lecturer’s claim from the explanation of how it works.
- **讲义与复习** — 在本机提取文字版 PDF 的术语。复习卡跳过未说完的引文，截断的尾句可编辑后重试。「解释」会将课堂观点和补充解释分开显示。
- **Captions and notes** — Hide Chinese during a bilingual lecture and bring it back without restarting. See elapsed time and review stages as notes are generated. Cancel or retry while keeping your previous notes.
- **字幕与笔记** — 双语课堂可随时隐藏和恢复中文，后台继续翻译。生成笔记时可查看耗时和复核进度，取消或重试时保留原有笔记。
- **Recording and copying** — Mac 0.2.7 shows whether macOS is waiting for permission or for audio. Press Resume once while a pause finishes. Pausing also pauses the saved audio. The app shows what it is saving and whether copying a caption succeeded.
- **录音与复制** — Mac 0.2.7 区分等待系统授权和等待音频。暂停时同步暂停音频文件的录制，点一次就能排队恢复。结束时提示实际保存的内容，复制字幕后显示结果。

If a previous import only shows “Slide 1”, import it again. Image-only PDFs still support preview without text extraction.

旧讲义若只显示「Slide 1」，请重新导入。纯图片 PDF 可以预览，暂不支持文字识别。

### [v95 · Classroom header](https://travel-checklist-wechat.dylandong4u.chatgpt.site/lecture-translator) · Mac 0.2.6

Short titles and notes take up less space. Both fields expand as you type and shrink when you delete text. On this Mac, build 0.2.6 kept the Dock icon visible through repeated switches between the main and compact windows and changes to Always on Top.

标题和备注框会随文字增减调整宽度，给顶部工具留出空间。Mac 版 0.2.6 已在本机验证，切换小窗和置顶状态时，程序坞图标持续可见。

### [v94 · Lecture titles](https://travel-checklist-wechat.dylandong4u.chatgpt.site/lecture-translator)

The title now comes before the note, matching the sidebar. Click the outlined field or pencil to rename a lecture. On small screens, edit the note from More.

标题在前，备注在后，顺序与侧边栏一致。点带铅笔图标的输入框即可改名。窄窗口下从「更多」编辑备注。

### [v93 · Classroom toolbar](https://travel-checklist-wechat.dylandong4u.chatgpt.site/lecture-translator)

Switch between captions, notes and key terms at the top of the classroom. Search opens on demand. In a narrow window, open the More menu for export. The start screen, recording controls and compact view are unchanged.

顶部可切换字幕、笔记和术语，也能打开课件、小窗和搜索。窄窗口下可从「更多」导出笔记。开课区、录音控制条和小窗内的布局保持原样。

### v92 · Permanent access

Administrators can remove an account’s expiry date without changing its role or monthly quota. A renewal from an older admin page won’t shorten permanent access.

管理员可以将账号设为永久有效。账号角色和每月用量上限保持不变。

### v91 · A more consistent workspace

The slide, compact window, search and export controls now line up. Settings use consistent menus and keep their header visible as you scroll.

### v90 · From live captions to revision

Added moment pins, slide matching, notes linked to slides, review cards and Anki export. The Mac app gained a floating caption window and a lighter icon.

### Earlier work · Reading live captions

English sentences can break into separate lines while translation is still in progress. The reading view follows the latest caption and lets you scroll back to check an earlier point.
