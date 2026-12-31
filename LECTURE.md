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

## Live release · 已发布

### [v98 · Mobile web and study location](https://travel-checklist-wechat.dylandong4u.chatgpt.site/lecture-translator)

Use the recording controls and read captions in portrait or landscape. The interface supports English and Chinese. Choose your study country at signup or change it in Settings between lectures. Beijing is available. Locations assigned to Frankfurt or Singapore cannot register until those services open. The app keeps existing accounts on their previous route until a location is chosen.

手机网页支持横竖屏、触控录音和中英文界面。注册时选择上课地点，课间可在设置中修改。目前仅北京接入点开放。分配至法兰克福或新加坡的地区暂时不能注册，也不会自动改走北京。

### Recognition options

**v97 · General and Ultra · 已发布** — The recording bar lets you choose where speech is recognized and compare Lite, Pro and Max. General keeps audio on a supported Mac running Mac 0.2.8 with the English speech assets installed on macOS 26+. Ultra sends it to Alibaba Cloud. Both use cloud translation for bilingual captions. Browsers use Ultra only. Ultra time counts toward the monthly total.

在主页下方切换识别方式，查看剩余总课时和其中可用的 Ultra 时长。General 需要 Mac 0.2.8、macOS 26 及英语语音资源；浏览器只支持 Ultra。套餐对照已上线，但不包含结账功能。

| Plan | Monthly hours | Including Ultra | Month | Quarter | Year |
| --- | ---: | ---: | ---: | ---: | ---: |
| Lite | 30 | 2 | ¥29 | ¥69 | ¥249 |
| Pro | 80 | 6 | ¥59 | ¥149 | ¥549 |
| Max | 120 | 10 | ¥89 | ¥219 | ¥799 |

Each hour of Ultra uses one hour of the total. Quotas renew monthly on the UTC signup anniversary, including quarterly and yearly plans. General reports a cumulative sample count; Ultra is metered on the relay. Existing access expiration and token limits still apply. Admins can assign plans to time-limited accounts without resetting usage. New finite accounts use Lite by default. Admins and existing unlimited accounts retain their access.

## Development preview · 开发中

### iPhone General · 未上线

The iOS 26+ development client uses Apple Speech for on-device US English recognition. Translation still sends text to the cloud. Signing and real-device testing are pending. Safari uses Ultra for cloud recognition.

iPhone 原生客户端正在测试，本机识别美式英语，译文仍需联网。Safari 使用 Ultra 云端识别。

### Caption research

- **Caption lab · 字幕测试** — Choose a clip from your own audio and compare translations side by side. Seven test pages also cover timing, quiet speech and false captions during music. Six routes completed the initial sample set. This experiment is separate from the live app.
  可自选音频片段并排对照译文。已用课堂、轻声和音乐片段测试六组方案。还有一组尚未完成，结果仅供比较。

- **Lecture vocabulary experiment · 未上线** — Two on-device recognizers check technical terms and spoken quantities. Only recurring terms heard in the audio become hints. Tests include similar everyday phrases and genuine numbers.
  两个本地识别器交叉核对课件术语和数字。课件中的高频词需要先在音频里得到确认，才会用于提示。测试也覆盖了容易混淆的普通表达和真实数字。

- **Three-way caption lab · 未上线** — Compare Apple Speech with Whisper and lecture context, cloud Paraformer, and Apple Speech alone. Each translates the same audio into Chinese. Hide the names during replay to rate the results.
  在 Mac 上用同一段音频对照 C 上下文预译、Paraformer 和 Mac 原生识别。回放时可以先盲评，再揭晓方案名称。

- **Clara** — Ask a question about the lecture, then follow up in the same conversation.
- **Desktop** — The compact caption window has a transparent background. A disconnected stream no longer leaves the recording controls locked.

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
