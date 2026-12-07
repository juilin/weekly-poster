# Manual acceptance cases

Use the original fictional settings below; no external images are required.

| Input | Observable result |
| --- | --- |
| 「沒想法」 | Three distinct actions and ways of displaying the copy; no image until a concept is selected or delegated. |
| 「天文台：兩個紙雕小機器人掀開罩布，露出 CV週報完成。」 | Starts with an actual composition draft when image tools exist; the hands, cloth and lettering read clearly. |
| 「只評論這張圖，先別生圖。」 | Gives a visual review only; no image call. |
| 「把文字改成 CV Weekly Report ✓，其餘不動。」 | Exact case, spaces and check mark preserved; no unnecessary changes to the scene. |
| 「找回第一版的粉彩質感，但保留第二版的文字和手勢。」 | Earlier texture returns while later edits remain intact. |
| Repeat the observatory request without image tools. | Returns one useful rendering prompt and clearly states no image was generated. |

## Entry and revision routing

| Input | Observable result |
| --- | --- |
| “Review this attached poster. Do not render.” | Inspects the supplied image; does not ask for a theme or generate a replacement. |
| 「同一張，改成紙雕風」 with a selected reference image | Starts from the reference and preserves the existing composition and display text. |
| 「同一張，改成紙雕風」 without access to the reference | Requests the source image rather than generating an unrelated draft. |
| 「主題是天文台，先只給我三個構圖想法」 | Gives ideas without calling an image tool, even when one is available. |
| 「先做草稿，畫風我再挑」 | Shows a draft and style recommendation, then waits rather than finalizing immediately. |
