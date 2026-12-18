# 704公告系統使用說明中心

## 各系統登入網址

| 身分 | 登入網址 |
| --- | --- |
| 學生 | [學生登入](https://easonlin2013927.github.io/704-class-system/student/) |
| 教師 | [教師登入](https://easonlin2013927.github.io/704-class-system/teacher/) |
| 維護人員（管理員） | [維護人員登入](https://easonlin2013927.github.io/704-class-system/admin/) |

請使用符合帳號角色的入口。更換網址不會取得其他角色的權限。

請依照自己的身分選擇手冊：

- [學生使用手冊](https://github.com/easonlin2013927/704-class-system/wiki/Student%E2%80%90Guide)：登入、尋找公告、閱讀重點與排除問題。
- [教師使用手冊](https://github.com/easonlin2013927/704-class-system/wiki/Teacher%E2%80%90Guide)：撰寫、格式設定、發布、置頂、修改與刪除。
- [維護人員／管理員使用說明](https://github.com/easonlin2013927/704-class-system/wiki/Maintenance%E2%80%90Guide)：管理公告、建立帳號、設定全站跑馬公告及排除問題。
- [管理員部署與設定](https://github.com/easonlin2013927/704-class-system/wiki/Administrator%E2%80%90Setup)：資料庫、部署與主機維護。

管理員擁有教師的全部公告權限，並可新增學生、教師、管理員帳號及調整角色。管理員也能編輯顯示在登入頁與登入後頁面頂端的全站跑馬公告。請閱讀管理員手冊了解詳細步驟。

公告與帳號由雲端 PostgreSQL 集中管理，不會因清除瀏覽器資料或更換裝置而消失。公告不會自動到期；教師或管理員刪除後才會移除。管理員仍應定期備份資料庫。

API 與資料庫已完成連接，請使用管理員配發的帳號登入。

## v0.10.1 頁面導覽

首頁顯示公告搜尋、列表及活動倒數卡片；教師與管理員將滑鼠移入或點擊「新增」，即可選擇建立公告或活動。所有人直接在首頁查看活動倒數，「設定」進入個人或網站設定；屋子圖示隨時返回公告首頁。管理員在設定頁查看表格形式的服務、資料筆數及執行環境狀態；進入「帳號管理」先看人員清單，按「建立人員」才顯示表單。


## 帳號建立（v0.9.1）

管理員可建立所有角色；教師可由「學生帳號 → 建立學生」建立學生帳號。帳號不限定電子郵件，姓名及密碼沒有長度限制且可留空，登入帳號仍須填寫且不可重複。教師可建立、查看及編輯學生，不能建立教師或管理員。


## 帳號編輯與登入控制

建立或編輯人員時，可勾選「登入時要求更換密碼」與「停用帳戶」。名單提供「編輯」入口，教師可編輯學生，管理員可編輯所有角色。未勾選「重設密碼」時保留原密碼；停用或編輯後原有登入失效，要求換密碼的人員須先完成密碼變更才能使用系統。


## 個人化與評論（v0.10.0）

所有身分可由「設定 → 個人化」選擇 7 種顯示風格、設定暱稱與上傳頭像；公告作者可選擇開啟評論區。請參考[個人化設定說明](https://github.com/easonlin2013927/704-class-system/wiki/Personalization)。學生登入頁首顯示「班級公告」。


## 小老師（v0.13.0）

[小老師使用手冊](https://github.com/easonlin2013927/704-class-system/wiki/Assistant)。小老師與教師共用[教師／小老師登入入口](https://easonlin2013927.github.io/704-class-system/teacher/)，可發布及管理公告與活動，無人員帳號管理及網站管理權限。管理員可在建立或編輯人員時指派小老師角色。


## 班級生活（v0.14.0）

- [學生作業、提醒、聊天與行事曆手冊](https://github.com/easonlin2013927/704-class-system/wiki/StudentLife)：只包含學生入口及學生操作。
- [教師與管理員班級管理手冊](https://github.com/easonlin2013927/704-class-system/wiki/Classroom)：科目、作業、缺交、個別評語、聊天管理及校內 iPad 連線排解。

作業預設全班，可指定學生；完成勾選依帳號分別保存。缺交及評語只對當事學生顯示。行事曆整合作業截止、活動起訖與個人事項。學生可互相私訊及建立群組，管理員可處理檢舉或停用聊天。


## 新連線入口（v0.14.1）
網站已改用 Workers API，原有帳號及資料保留。請使用上方新版登入入口。學校 Wi-Fi 的 iPad 已確認可開啟新健康檢查頁，實際登入仍需在裝置測試。

[教師與管理員連線排解](Classroom) · [Worker 部署及配額說明](https://github.com/easonlin2013927/704-class-system/blob/main/deploy/worker/README.md)


## v0.15.0 新功能
登入後可使用儀表板查看時間與資訊總覽，個人化設定可上傳圖片或 GIF 桌布。學生成績簿可由學生、教師及管理員登錄；教師及管理員可查看所有學生的成績。管理員可在聊天紀錄查看群組與私訊。

## 系統故障與診斷

自 v0.49.0 起，故障卡片提供診斷代碼與參考資訊。請見[系統錯誤代碼與故障排查](https://github.com/easonlin2013927/704-class-system/wiki/System-Error-Codes)。

[一鍵問題回報（v0.50.0）](https://github.com/easonlin2013927/704-class-system/wiki/One-Click-Reports)

[外部監測、異地備份與預定檢修](https://github.com/easonlin2013927/704-class-system/wiki/Operations-and-Backups)

[完整備份下載與上傳還原](https://github.com/easonlin2013927/704-class-system/wiki/Local-Backup-and-Restore)

[AgentMail 寄件設定](https://github.com/easonlin2013927/704-class-system/wiki/AgentMail-Setup)

[SYS-WEB-006：測試郵件畫面錯誤](https://github.com/easonlin2013927/704-class-system/wiki/SYS-WEB-006)

[系統郵件 HTML 與樣式](https://github.com/easonlin2013927/704-class-system/wiki/Email-Templates)

[寄信拒絕原因與重試規則](https://github.com/easonlin2013927/704-class-system/wiki/Mail-Delivery-Diagnostics)


[Brevo 寄件設定與 SMTP 金鑰](https://github.com/easonlin2013927/704-class-system/wiki/Brevo-Setup)


[Gmail 系統寄件、顯示名稱與頭像](https://github.com/easonlin2013927/704-class-system/wiki/Gmail-System-Sender)

