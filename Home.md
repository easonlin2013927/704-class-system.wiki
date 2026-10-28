# 704公告系統使用說明中心

## 各系統登入網址

| 身分 | 登入網址 |
| --- | --- |
| 學生 | [學生登入](https://easonlin2013927.github.io/704-announcement-system/?v=0.8.0#/student/login) |
| 教師 | [教師登入](https://easonlin2013927.github.io/704-announcement-system/?v=0.8.0#/teacher/login) |
| 維護人員（管理員） | [維護人員登入](https://easonlin2013927.github.io/704-announcement-system/?v=0.8.0#/admin/login) |

請使用符合帳號角色的入口。更換網址不會取得其他角色的權限。

請依照自己的身分選擇手冊：

- [學生使用手冊](https://github.com/easonlin2013927/704-announcement-system/wiki/Student%E2%80%90Guide)：登入、尋找公告、閱讀重點與排除問題。
- [教師使用手冊](https://github.com/easonlin2013927/704-announcement-system/wiki/Teacher%E2%80%90Guide)：撰寫、格式設定、發布、置頂、修改與刪除。
- [維護人員／管理員使用說明](https://github.com/easonlin2013927/704-announcement-system/wiki/Maintenance%E2%80%90Guide)：管理公告、建立帳號、設定全站跑馬公告及排除問題。
- [管理員部署與設定](https://github.com/easonlin2013927/704-announcement-system/wiki/Administrator%E2%80%90Setup)：資料庫、部署與主機維護。

管理員擁有教師的全部公告權限，並可新增學生、教師、管理員帳號及調整角色。管理員也能編輯顯示在登入頁與登入後頁面頂端的全站跑馬公告。請閱讀管理員手冊了解詳細步驟。

公告與帳號由雲端 PostgreSQL 集中管理，不會因清除瀏覽器資料或更換裝置而消失。公告不會自動到期；教師或管理員刪除後才會移除。管理員仍應定期備份資料庫。

API 與資料庫已完成連接，請使用管理員配發的帳號登入。

## v0.8.0 頁面導覽

首頁顯示公告搜尋、列表及活動倒數卡片；教師與管理員將滑鼠移入或點擊「新增」，即可選擇建立公告或活動。所有人直接在首頁查看活動倒數，「設定」進入個人或網站設定；屋子圖示隨時返回公告首頁。管理員在設定頁查看表格形式的服務、資料筆數及執行環境狀態；進入「帳號管理」先看人員清單，按「建立人員」才顯示表單。


## 帳號建立（v0.8.0）

管理員可建立所有角色；教師可由「學生帳號 → 建立學生」建立學生帳號。帳號不限定電子郵件，姓名及密碼沒有長度限制且可留空，登入帳號仍須填寫且不可重複。教師只能建立及查看學生，不能建立教師或管理員。
