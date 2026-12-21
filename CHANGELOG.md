# Changelog

All notable changes to the Livebuy Android SDK (distributed via this mirror repository) will be
documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

> **Distribution.** The SDK ships as three prebuilt AAR modules (`tv.livebuy:livebuy` /
> `tv.livebuy:livebuy-ui` / `tv.livebuy:livebuy-reference-ui`) served as a static Maven repository via
> GitHub Pages (`https://ariesweng.github.io/livebuy-android-sdk/`). The published Maven `version` is
> read from `LIVEBUY_MAVEN_VERSION` at release time; the channel itself is version-agnostic.

## [4.41.0] - 2026-12-21

> **Minor（iOS＋Android 同發）。** 只動 reference-ui（`LivebuyReferenceUI`／`livebuy-reference-ui`）：主色與字級的合併順序改為 host 優先；輪播與影音商城新增 host 可覆寫背景色與文字色的參數；色碼解析規則統一。
> `LivebuySDK`（core）與 `LivebuyUI`（view-model）原始碼沒有變更。**新增選填公開參數、無簽章破壞**；有兩項預期內的行為改變（見下，⚠️）。完整敘述見 [`docs/release-notes/v4.41.0.md`](../docs/release-notes/v4.41.0.md)。

### Added

- `LivebuyWidgetConfig`（drop-in `LivebuyWidget` 設定）新增選填 `widgetTextColor`／`widgetBackgroundColor`（預設 `nil`／`null`）：host 可覆寫輪播與影音商城的文字色與背景色。優先序：host 設定 > 後台 widget 顏色（`widget_color`／`widget_bgcolor`）> 內建預設。只作用輪播與影音商城兩個列表表面，不影響懸浮窗、縮小窗與播放器。Android 的 `WidgetOverlayView` 也開放同名參數。不檢查對比度、不支援透明。

### Changed

- ⚠️ 主色（`primaryColor`）與字級（`fontScale`）的合併順序改為 **host 設定 > 後台 `sdkConfig.theme` > 內建預設**（原為後台優先）。同時有 host 設定與後台設定的 host，畫面會改採 host 的值。目前正式機沒有商家設定 `sdkConfig.theme`，實際不受影響。
- ⚠️ 色碼解析統一為「整串去空白後，可有 `#`，3 碼縮寫或 6 碼 ASCII 十六進位」，其餘一律視為沒給（落到下一層）。過去 iOS 會吃前綴相符的怪字串、Flutter 會吃帶正負號字串、Android 會吃全形數字；四端現在一致。

## [4.40.1] - 2026-12-19

> **Patch（iOS＋Android 同發）。** `show_stock` 缺鍵／null／無法解碼時，core 預設由隱藏庫存改為顯示庫存。
> 只動 `livebuy`（core）；`livebuy-ui` 與 `livebuy-reference-ui` 沒有變更。**無公開型別／方法變動、無 BREAKING**；有一項預期內的行為改變（見下，⚠️）。完整敘述見 [`docs/release-notes/v4.40.1.md`](../docs/release-notes/v4.40.1.md)。

### Fixed

- `/sdk/video`、`/sdk/widget`、`/sdk/widget/live` 回應的 `shop.show_stock`（及 widget 影片的 `show_stock`）缺鍵、null 或無法解碼時，預設由「隱藏庫存」改為「顯示庫存」，與後端 `shops.show_stock NOT NULL DEFAULT 1` 及 reference-ui 對 `extensions.show_stock` 的缺值處理一致；後端明確送 `0`／`false` 仍隱藏；`is_subscribe` 缺值仍為 `false`。

### Changed

- ⚠️ **回應缺 `show_stock` 欄位的 host（例如舊後端），庫存數字由隱藏變為顯示。** 正常後端恆送該欄位，行為不變。公開型別不變。

## [4.40.0] - 2026-12-19

> **Minor（iOS＋Android 同發）。** 新增第六語系泰文 `th-TH`（後端已於 2026-12-16 新增）。
> 動到 `livebuy`（core）與 `livebuy-reference-ui`（reference-ui）；view-model 沒有變更。**無公開型別／方法被移除或改名、無 BREAKING**；
> 有一項預期內的行為改變（見下，⚠️）。完整敘述見 [`docs/release-notes/v4.40.0.md`](../docs/release-notes/v4.40.0.md)。

### Added

- 泰文 `th-TH`：`configure(lang:)`／`setLanguage` 接受 `th-TH`；裝置語言為泰文（`th`、`th-TH`、`th_TH` 等）且 host 未指定時自動使用 `th-TH`；請求 `lang` 的送出規則不變；後端回傳的 `th-TH`（`/sdk/widget` `lang`、`/sdk/config` `extensions.lang`）依既有優先序採用。
- drop-in 預設 UI 的泰文文案（含錯誤、檢舉／封鎖／條款同意、搶購下標）與泰文預告日期格式（`11 มิ.ย.`，固定西曆）。
- core 聊天室組字泰文句型（加入、購買、中獎、活動公告、下單規則等），逐字取自後端泰文語言檔。

### Changed

- ⚠️ **泰文裝置、host 未指定語言時，畫面語言由英文變為泰文**（過去不支援泰文而落到 `en`）。要維持英文請明確指定 `lang = "en"`。
- ⚠️ **泰文譯文有 75 個 key 為自行翻譯、尚未經泰語母語者審閱**（含檢舉／封鎖／條款同意等）；面向泰國使用者前請母語者確認。
- 裸碼 `th` 傳給 `configure(lang:)` 不被接受（與 `ms`／`id` 一致），請用 `th-TH`。

## [4.39.0] - 2026-12-18

> **Minor（iOS＋Android 同發）。** 直播懸浮入口自動套用後台 `floating_setting`、沒有直播時顯示影片、App 回前景自動重抓 `/sdk/config`、容忍 `/sdk/widget/live` 的 null 網址。
> 動到 `livebuy`（core）與 `livebuy-reference-ui`（reference-ui）；view-model 沒有變更。**無公開型別／方法被移除或改名**；
> 有一項小型源碼層變動與數項行為改變（見下，⚠️）。完整敘述見 [`docs/release-notes/v4.39.0.md`](../docs/release-notes/v4.39.0.md)。

### Added

- 直播懸浮入口（`LivebuyLiveEntry`）自動讀取 `/sdk/config` 的 `extensions.floating_setting`（`enable`／`position`／`timing`／`delay`）；優先序：host 明確填的值 > 後台設定 > 內建預設。`enable` 明確關閉時不輪詢、不渲染。冷啟動第一輪先等設定就緒（上限約 5 秒量級）。
- 沒有直播時，浮窗可顯示後端選出的影片（有可播放網址即顯示）；LIVE 標籤只給 `type == 2` 且 `liveStatus == 1`；後台 `live`、`video` 皆關閉時不發請求。
- core：App 回前景自動重抓 `/sdk/config`（限流 10 秒、失敗保留原值），事件 `SDK_CONFIG_REFRESHED`／`SDK_CONFIG_LOAD_FAILED` 新增 `source: "foreground"`；目前無 opt-out。 Android 不新增任何依賴。

### Changed

- ⚠️ **預設落點可能由右下變左下**：後端在商家沒設定時補入 `left_bottom`；沒有明確填 `position` 的 host 以後台為準。要維持右下請明確填 `position`。
- ⚠️ **`LivebuyLiveEntryConfig.delaySeconds` 預設值由 `3` 改為公開常數 `LB_LIVE_ENTRY_DELAY_UNSET`**：型別仍為 `Long`，JVM 簽章不變（二進位相容）；讀取該欄位的 host 不再得到 `3`，明確寫入的值優先。後台小數秒延遲會截斷為整數秒。
- ⚠️ **浮窗可能出現回放**；直播結束訊號只收直播浮窗。外部平台直播（`liveStatus == 3`）現在也會以非直播樣式出現；`type == 2` 但網址全空的直播現在會隱藏。
- ⚠️ 回前景會多 1 次 `/sdk/config` 請求（只帶 `shop_id`，不帶歸因欄位或 `lang`）；設定換新後浮窗最多再等一輪（≤30 秒）才套用。

### Fixed

- `/sdk/widget/live` 的 `liveurl`／`playbackurl`／`cover` 為 `null` 或缺 key 時視為空字串，不再讓整筆解碼失敗。

## [4.38.0] - 2026-12-17

> **Minor（iOS＋Android 同發）。** 條款同意改為「進入主播放時」跳出（取代 `4.37.0` 的「第一次看到聊天室留言」）；只動 `livebuy-ui`（view-model）的行為，
> `livebuy`（core）與 `livebuy-reference-ui` 的發佈內容沒有變更。**無公開 API 變動、無 BREAKING**，但 drop-in 預設行為改變，故判 minor。
> 完整敘述見 [`docs/release-notes/v4.38.0.md`](../docs/release-notes/v4.38.0.md)。

### Added

- （無）

### Changed

- ⚠️ **drop-in 行為改變（view-model，`livebuy-ui`）**：商家啟用 moderation、使用者尚未同意、本次播放 session 未明確按「暫不同意」時，播放狀態第一次進入 `playing`（每一次 `playing` 通知都判定）即跳出條款；
  不再依賴聊天列（聊天室關閉或沒有留言也會跳）。片頭（`startScreenPlaying`）與直播預告倒數（`awaitingLive`）期間不跳；直播與回放一致。
- 同意／拒絕語意不變：「同意並繼續」寫裝置紀錄；只有明確按「暫不同意」才算拒絕（只關閉、不寫紀錄、同一次播放 session 內不再問）；**拒絕後每次開新播放器再問**，同一播放器內就地換片不重問；已同意任何情況都不再問。
  保險攔截（第一次檢舉／封鎖前攔截）與 `hostManaged`（SDK 不顯示條款）不變。
- `LBModerationPendingAction.CHAT_ENTRY` 保留原名，語意改為「進場」；公開型別無變動（`DefaultModeration.hasChatProvider`、`chatBecameVisible()`、事件 `ChatBecameVisible` 等被移除或改名者皆為 internal）。

### Fixed

- （無）

## [4.37.0] - 2026-12-17

> **Minor（iOS＋Android 同發）。** 留言檢舉與封鎖調整：host 可自理條款同意、條款同意提前、檢舉成功立刻隱藏該則留言、長按選單末項改「封鎖名單」；
> 動到 `livebuy`（core）、`livebuy-ui`（view-model）、`livebuy-reference-ui`（drop-in 像素）。
> ⚠️ **view-model 公開型別 BREAKING（源碼層，小）**：`LBModerationPendingAction` 新增「進聊天室」值、`termsConsent` 的 `target` 可為空；只影響對這兩個型別做窮舉或直接讀取的 host。
> 完整敘述見 [`docs/release-notes/v4.37.0.md`](../docs/release-notes/v4.37.0.md)。

### Added

- **`moderationTermsMode`（core）**：`LivebuySDK.configure(... moderationTermsMode =)`（兩個變體都有）與 `LivebuySDK.currentModerationTermsMode()`（`LBModerationTermsMode`：`SDK_MANAGED` 預設／`HOST_MANAGED`）。`.sdkManaged`／`SDK_MANAGED`：條款由 SDK 顯示與管理；`hostManaged`／`HOST_MANAGED`：SDK 不顯示條款對話框、不攔截檢舉／封鎖，視為已同意——
  **同意由 host 負責**。只影響條款同意（入口仍只看 `sdkConfig.moderation.enabled`），純記憶體、**每次 `configure` 都要帶**，未帶回到預設。

### Changed

- ⚠️ **BREAKING（view-model 公開型別，源碼層，小）**：`LBModerationPendingAction` 新增 `CHAT_ENTRY`，`LBModerationState.TermsConsent.target` 可為 `null`（`TermsConsent(null, CHAT_ENTRY)`）；對這兩個型別做窮舉 `when` 或直接讀 `target` 的 host 需調整。只用 drop-in 或只呼叫 `DefaultModeration` 動作方法的 host 不受影響；沒有公開 API 被移除或改名（`DefaultModeration` 建構子仍是 `internal`）。
- **條款同意提前（view-model，`livebuy-ui`）**：商家啟用 moderation、使用者尚未同意、本 session 尚未明確按「暫不同意」時，第一次看到聊天室留言即跳出條款（原本在第一次檢舉／封鎖才跳；該攔截保留為保險）。
  `hostManaged` 不進條款流程。
- **檢舉成功立刻隱藏（view-model）**：送出成功後立即從畫面移除被檢舉的那一則留言（直播與回放一致，仍顯示「已檢舉」提示）。
- **長按選單最末入口文案（`livebuy-reference-ui`）**：「封鎖名單與聯絡我們」改為「封鎖名單」（`moderation_action_blocklist` 五語系，與「⋯」更多選單同值）；聯絡信箱提示仍在封鎖名單畫面。
- ⚠️ **drop-in 行為改變**：未同意條款的新使用者一進直播（`sdkManaged`、後端 `extensions.moderation.enabled` 為 1）即會看到條款框。

### Fixed

- （無）

## [4.36.0] - 2026-12-16

> **Minor（iOS＋Android 同發）。** 新增留言檢舉與封鎖（App Store 1.2）、自己的留言不可長按、歡迎訊息 `greeting` 與 AI 回覆 `ai_name`；
> 動到 `livebuy`（core）、`livebuy-ui`（view-model）、`livebuy-reference-ui`（drop-in 像素）。
> ⚠️ **源碼層 BREAKING（小）**：`LBMessageKind` 新增 `Greeting`，對它寫了沒有 `else` 的窮舉 `when` 表達式的 host 需補一個分支；沒有移除、改名或改簽章的公開 API。
> 留言檢舉與封鎖需後端正式機部署相關端點才會有資料（待後端確認）。完整敘述見 [`docs/release-notes/v4.36.0.md`](../docs/release-notes/v4.36.0.md)。

### Added

- **留言檢舉與封鎖（core）**：`LivebuySDK.reportComment(videoId, commentId, reason, note = null)`、`blockUser(videoId, commentId)`（回 `LBBlockResult`）、
  `unblockUser(blockId)`、`fetchBlockedUsers(shopId)`（回 `List<LBBlockedUser>`）；皆為 `suspend`；`sdkConfig.moderation`（`LBModerationConfig`）（來自 `/sdk/config` 的 `extensions.moderation`：
  `enabled`／`contact_email`／`terms_url`／`report_reasons`）；`LBComment.id`／`author`、`LBPushMsg.author`、`LBPinnedMessage.author`、輪詢回應的 `removedIds`；被限流時沿用既有錯誤，
  用 `LBError.backendErrorCode == "rate_limited"` 判讀。入口只依 `sdkConfig.moderation.enabled`。
- **自己的留言不可長按**：`LivebuySDK.isOwnAuthorKey(author)`（純記憶體，`clearUser()` 清空）。
- **留言檢舉與封鎖（view-model，`livebuy-ui`）**：`DefaultModeration` 狀態機（長按判定、檢舉／封鎖／解除、封鎖名單、`removed` 與封鎖後清畫面、outcome）；
  條款同意存裝置（`SharedPreferences` 檔 `lb_sdk_prefs`，key `lb_moderation_terms_accepted`，`clearUser()` 不清）。
- **留言檢舉與封鎖（drop-in 像素，`livebuy-reference-ui`）**：長按留言選單、檢舉理由、條款同意、封鎖名單、「⋯」入口（啟用時取代直播底部列分享鈕，分享收進選單）、結果提示；
  新增 25 個 `moderation_*` 五語系文案（zh-CN／ms-MY／id-ID／en 為機器翻譯、待母語者確認）。
- **歡迎訊息與 AI 名稱（core）**：`LBMessageKind.Greeting`；`LBPushMsg`／`LBComment` 新增 `aiName`，AI 回覆的名字以 `ai_name` 優先；`POLL_RECEIVED`／`CHAT_HISTORY_LOADED` payload 帶 `ai_name`。
- `BackendErrorCode` 目錄新增 `comment_not_found`、`report_not_allowed`、`block_not_allowed`、`block_not_found`（不新增公開 error kind）。

### Changed

- ⚠️ **BREAKING（源碼層，小）**：`LBMessageKind` 新增 `Greeting`；host 若對 `LBMessageKind` 寫了沒有 `else` 的窮舉 `when` 表達式，需補 `Greeting` 分支。
- ⚠️ **drop-in 行為改變**：後端 `extensions.moderation.enabled` 為 1 時，直播底部列的分享鈕改為「⋯」，分享收進選單。
- 聊天室：歡迎訊息改用主播回覆版型；回放的 AI 回覆帶 AI 標與引用；AI 標改實心灰底、被回覆內容改為名稱上方一行灰色引用列（對齊網頁前台）。
- `LBPushMsg`／`LBComment` 等模型新增帶預設值的 optional 欄位（`author`、`aiName`、`id`），源碼相容。

### Fixed

- （無）

## [4.35.0] - 2026-12-02

> **Minor（iOS＋Android 同發）。** 新增通行證模式，只動 `livebuy`（core）；**無 BREAKING**（公開建構子 `APIClient(apiKey, secret, …)` 保留），`livebuy-ui`／`livebuy-reference-ui` 零變更。
> 通行證模式需後端 `sdk-short-lived-token` 在正式機上線才可用；HMAC 模式不受影響。完整敘述見 [`docs/release-notes/v4.35.0.md`](../docs/release-notes/v4.35.0.md)。

### Added

- **通行證模式**：`LivebuySDK.configure(context, accessTokenProvider, shopId, memberId = null, memberName = null, …)`，App 內不放 secret，請求改送
  `Authorization: Bearer <token>`；新公開型別 `LBAccessTokenRequest`、`LBAccessToken`（含 `expiresAtUnixSeconds: Long` 建構子）、`LBAccessTokenProvider`（`suspend` 函式型別，在 `tv.livebuy.sdk.models`）。
  SDK 快取通行證、到期前 60 秒換新、併發只換發一次；`auth_token_expired`／`auth_token_invalid` 換發並重送一次；`token_shop_mismatch` 不重試。
  `login`／`bindSession` 先換綁會員通行證，`clearUser()` 改用訪客通行證；`memberId` 讓開 App 已登入時第一張就綁會員。
- `BackendErrorCode` 目錄新增 `auth_token_invalid`、`auth_token_expired`、`token_shop_mismatch`（不新增公開 error kind）。

### Changed

- （無；既有 `apiKey + secret` 的 `configure` 行為與請求內容不變）

### Fixed

- （無）

## [4.34.0] - 2026-11-27

> **Minor（iOS＋Android 同發）。** 資安稽核 run-1 修正，動 `livebuy`（core）、`livebuy-ui`（view-model）、`livebuy-reference-ui`；
> **源碼面無 BREAKING**（無移除、改名、改簽章），但有升級後可見的行為變化（⚠️）。完整敘述見 [`docs/release-notes/v4.34.0.md`](../docs/release-notes/v4.34.0.md)。

### Added

- `ExternalLive.externalLiveDecision(urlString)`（`livebuy-reference-ui`）：回傳外部直播的 `LBURLOpenDecision`，不是外部直播時回 `null`。

### Changed

- ⚠️ **`clearUser()` 換一組新的訪客 id 並清除訪客暱稱**（`livebuy`）：每次登出都把 `lb_guest_id` 換成新的隨機 UUID、清掉 `lb_guest_nickname`；
  `fbp`／`fbc` 不動；`setUser`／`login`／設暱稱不換。`bindSession` 切帳號時 B 的登入帶新的 `guest_id`。自己存 `guestId` 的 host 登出後請重新讀取。
- ⚠️ **搶購得標自動確認**（`livebuy`）：`shop_cart_synced = true`（168money／直播管家）取單成功後，SDK 在派完 `CART_ADD_REQUEST`／`BID_WON`
  後自動送 `bidconfirm`；失敗在之後的輪次重試（上限 12 次）。重開播放器或切回同片不再重派事件。168+EC 不變，仍由 host 呼叫 `confirmBidWin`。
- **`setFbclid`／`captureAdClick` 只接受 1–500 個 `[A-Za-z0-9_-]` 字元**（`livebuy`），不符合整筆忽略、不覆寫既有 `fbc`。
- **外部直播 `liveurl` 與聯絡商家連結先過 `LBURLOpenPolicy.decide`**（`livebuy-reference-ui`）：外部直播限 `http(s)`，其他協定即使網域命中也改走點影片流程。drop-in「聯絡商家」：`livebuy.tv` 開站內瀏覽器、其他可開網址交給系統、不可開的不做事。
- **登出或換會員時清除上一位觀眾的中獎／領獎／得標狀態**（`livebuy-ui`）：晚到的領獎結果丟棄，`confirmBidWin` 不替上一位送；訪客登入、同一會員重複登入不清。

### Fixed

- 登出後才回來的 `login()`／`bindSession()` 結果不再寫入 token、不再派 `logged_in`，改丟取消型錯誤（`livebuy`）。
- 登入身分改變時重設得標取單狀態，不再派上一位會員的 `CART_ADD_REQUEST`／`BID_WON`（`livebuy`）。
- `AUTH_STATE_CHANGED`（`logged_in`）比照 iOS 帶 `external_user_id`，`LBUser.externalUserId` 為 `null` 時不帶（`livebuy`）。
- 訪客聊天暱稱檢查遇網路錯誤／JSON 解析失敗／空回應不再讓 App 閃退，改回報聊天錯誤（`livebuy`）。
- GET 請求參數逐一做 RFC 3986 百分比編碼，一般英數值不變（`livebuy`）。
- drop-in 商品價格與折扣遇 NaN／無限大／超出整數範圍時顯示空白、不畫徽章；價格超過約 21 億不再被截成 2147483647，折扣超出 32-bit 整數時不顯示（`livebuy-reference-ui`）。
- 遠端圖片每次解碼最多 4096×4096 像素，超過才依比例縮小（`livebuy-reference-ui`）。
- 文件註解訂正（`LBURLOpenPolicy`、`confirmBidWin`、`BID_WON`），零行為變動。

## [4.33.1] - 2026-11-23

> **Patch（Android-only）。** 只動 `livebuy`（core）的 `LivebuyPlayerView.togglePlayPause()` 判斷方式、**無 BREAKING**、
> 零 public 符號變動；`livebuy-ui`／`livebuy-reference-ui` 原始碼零變更，僅隨版號。iOS 不發，維持 `4.33.0`。完整敘述見
> [`docs/release-notes/v4.33.1.md`](../docs/release-notes/v4.33.1.md)。

### Added

- （無）

### Changed

- （無）

### Fixed

- **暫停後第一次按播放鈕看似沒反應**（`livebuy`）：`LivebuyPlayerView.togglePlayPause()` 原本看 `playerState == PLAYING` 決定方向，
  但宿主 `pause()`、自動子母畫面 fallback 暫停、`LivebuyPlayerActivity` 生命週期暫停都不會更新 `playerState`，第一下按播放會
  「再暫停一次」。現在改看觀眾正在看的那個 engine（片頭期間是片頭 engine）的播放意圖（`playWhenReady`）：暫停後第一下就播放。
  drop-in 播放鈕、core 播放控制鈕、片頭期間都適用。`ENDED`／`END_SCREEN_SHOWN`／`ERROR`／`AWAITING_LIVE` 時按下維持「播放」。
  - 行為差異：`LOADING`／`BUFFERING` 時按下，ExoPlayer（VOD／回放／片頭）會暫停，但緩衝完成後狀態可能短暫回報 `PLAYING`
    （影片實際是暫停的；下一次按仍會正確播放）；IVS 直播在 READY 時會自動播放，載入中按下的暫停會被蓋掉，與舊行為相同。
  - toggle 暫停後宿主再呼叫 `play()`，下一次 toggle 會暫停（舊行為會再呼叫一次 `play()`）。
  - 未經真機驗證。

## [4.33.0] - 2026-11-23

> **Minor（iOS + Android 同發）。** 只動 `livebuy`（core）、**新增公開 API、無 BREAKING**（只有新增，沒有改名、移除或改簽章；
> `LivebuyPlayerSource` 介面不變）。完整敘述見 [`docs/release-notes/v4.33.0.md`](../docs/release-notes/v4.33.0.md)。

### Added

- **宿主攔截後恢復播放器**：`LivebuySDK.resumeAfterIntercept()`（`@JvmStatic`）。宿主同步攔截 `PRODUCT_CLICK`／`AUTH_REQUIRED`／
  `INFO_CUSTOMER_SERVICE` 且 `autoPipOnIntercept = true` 時，SDK 會自動進子母畫面，進不了（例如沒有子母畫面功能的裝置）就暫停；
  宿主關掉自己的頁面回來後呼叫它：子母畫面中 → 回到全螢幕；因 fallback 暫停（且攔截前正在播放）→ 恢復播放；使用者自己暫停 →
  不恢復。SDK 以 `WeakReference` 記住最近一次觸發自動子母畫面的播放器（View 或 Activity）；沒有紀錄或播放器已釋放時不做事；
  從其他執行緒呼叫會 post 到主執行緒。
- `LivebuyPlayerView.enterPiP()`／`exitPiP()`／`isPiPActive`／`resumeAfterIntercept()`；`LivebuyPlayerActivity.resumeAfterIntercept()`
  （轉給內部 `LivebuyPlayerView`）。`enablePiP` 開著但不能進子母畫面（無宿主 Activity、API < 26、裝置沒有子母畫面功能、系統拒絕）
  時，`enterPiP()` 不進入、改派一次 `PIP_STATE_CHANGE(active = false)`；`enablePiP` 關閉時完全不做事。`exitPiP()` 以
  `ActivityManager.getAppTasks()` + `AppTask.moveToFront()` 把子母畫面 task 帶回前景（不需新權限、不建新 Activity）。
- `PiPHelper.exitPiP(activity): Boolean`（`PiPHelper` 為 public object，上述 `exitPiP()` 的底層；找不到 task 回 `false`、不拋例外）。

### Changed

- `LivebuyPlayerActivity.onStop()` 的生命週期暫停改走不清除 fallback 記號的內部路徑（暫停行為本身不變），讓宿主在上面開自己的
  Activity 回來後仍能恢復。
- 自動子母畫面的觸發條件、fallback 暫停、`CAPABILITY_WARNING`／`auto_pip_fallback` metric、View 模式 `requested = true` 請求事件
  與既有 `PIP_STATE_CHANGE` 時機都不變；不新增事件種類。內部 `PlaybackEngine` 介面新增 `playWhenReady`（`internal`，宿主不可見）。

### Fixed

- （無）

## [4.32.3] - 2026-11-23

> **Patch（iOS + Android 同發）。** 只動 `livebuy-ui`（view-model）、**無 BREAKING**、零 public 符號變動。完整敘述見
> [`docs/release-notes/v4.32.3.md`](../docs/release-notes/v4.32.3.md)。

### Added

- （無）

### Changed

- （無）

### Fixed

- **直播中商品資料刷新沒有即時反映到 view-model**（`livebuy-ui`）：ProductOverlay 快照原本只在商品 id 清單或介紹中商品改變時才更新，
  core 每 5 秒帶回的下標數（`buyingNum`）、庫存、售完等欄位變動被丟掉——搶購場下標後重開商品明細看不到「正在等待結果...」，
  直播中的庫存與「已售完」也不會即時更新。現改為依商品完整內容判斷變更；內容相同的刷新仍不通知。
- **聊天室「關鍵字+數量」下標沒有「已加入搶購」提示**（`livebuy-ui`）：關鍵字下標由 core 在背景送出，view-model 原本只在按鈕下標
  設定下標結果，所以關鍵字下標成功／失敗都不會提示（網頁會顯示「已加入搶購」）。現改為接收 core `BID_PLACE_RESULT`
  （`is_keyword` 為真），顯示與按鈕下標相同的提示；按鈕下標的事件與換片後才到的舊結果忽略。

## [4.32.2] - 2026-11-23

> **Patch（iOS + Android 同發；Android 自 `4.32.0` 直接升級，沒有 `4.32.1`）。** 只動 `livebuy-ui`（view-model）、**無 BREAKING**、零 public 符號變動。完整敘述見
> [`docs/release-notes/v4.32.2.md`](../docs/release-notes/v4.32.2.md)。

### Added

- （無）

### Changed

- （無）

### Fixed

- **drop-in 一般加購成功後商品明細不會自動收起**（`livebuy-ui`）：成功時 `DefaultPlayerTemplate` 一併收起商品明細
  （從清單進入的回到清單），對齊設計稿與網頁前台；失敗／需登入／重複加購保持開啟，不自動開購物車。未經真機驗證。

## [4.32.0] - 2026-11-21

> **Minor（iOS + Android 同發，皆自 `4.31.0`）。** 搶購場改用下標模式，動到 `livebuy`（core）、`livebuy-ui`（view-model）、`livebuy-reference-ui`。**源碼面無 BREAKING**（只加不減、
> 新參數都有預設值）；**⚠️ 行為改變**：搶購場直播中 drop-in／view-model 的「加入購物車」改為下標。
> 🔴 需要後端 `sdk-live-bid`；發版當下正式機尚未部署，部署前搶購場下標會失敗。完整敘述見
> [`docs/release-notes/v4.32.0.md`](../docs/release-notes/v4.32.0.md)。

### Added

- core：`LivebuySDK.placeBid(...)` → `LBBidResult`、`LivebuySDK.confirmBidWin(videoId, buyingIds)`（`List<Long>`／`List<String>` 兩個多載，`suspend`）→ `List<LBBidConfirmItem>`；搶購登記 id 為 64 位元 `Long`。訪客下標派 `AUTH_REQUIRED`（`trigger_action="bid_place"`）。
- core：通知型事件 `BID_PLACE_RESULT`、`BID_WON`（SDK 輪詢到得標後自動取單再派發）。
- core：`CART_ADD_REQUEST` 新增 `cart_origin`（`normal`／`award`／`bid_won`），得標另帶 `buying_id`、`shop_cart_synced`
  （`true` 時 host 應忽略，不要重複入車）。
- core：`LBChannel.saleKeywordRequired`；`LBProduct`／`LBSpec` 的 `saleKeyword`、`buyingNum`、`totalBuyingNum`、`limitNum`。
- core：搶購場直播中、已登入時，聊天室「關鍵字＋數量」自動下標。
- view-model：商品明細 `bidWaiting`／`limitNum`／`buyButtonHidden`、`bidOutcome`、得標視窗狀態 `bidWon`（確認／取消）。
- reference-ui：「正在等待結果...」橫幅、「每人限購 N 組」、下標結果 toast、得標視窗「恭喜搶購成功」（商家 logo 或商店圖示、
  多筆滑動＋分頁圓點）；8 個新字串 key（五語系）。

### Changed

- ⚠️ view-model：搶購場直播中 `addToCart()` 改呼叫下標（不打 addcart），結果寫入 `bidOutcome`，成功時關閉商品明細；有限購時
  數量上限為 `min(庫存, limitNum)`；直播管家搶購場沒有搶購關鍵字的商品隱藏購買鈕。非搶購場、非直播中不變。
- reference-ui：領獎確認視窗商品提醒句 `win_submit_note_product` 的 en、id-ID 改用網頁版原句
  `*The prize will be automatically added as pending checkout items.`。

### Fixed

- 測試：`livebuy-reference-ui` release variant 單元測試 18 個固定失敗（compose rule 測試誤放共用 `src/test`）；搬到 `src/testDebug`。不影響發佈的 AAR。

## [4.31.0] - 2026-11-18

> **Minor（iOS + Android 同發，皆自 `4.30.2`）。** 只改 `livebuy-reference-ui` 字串表的值；`livebuy`（core）與 `livebuy-ui`
> 原始碼零變更，僅隨版號。**無 BREAKING、零公開符號變動。** host 的 UI 測試若寫死 drop-in 顯示文字需更新。
> 完整敘述見 [`docs/release-notes/v4.31.0.md`](../docs/release-notes/v4.31.0.md)。

### Added

- （無）

### Changed

- **drop-in 文案對齊網頁版用字**（reference-ui 五語系字串表，只改值；key 與佔位符不變）：網頁前端在同一畫面已有譯文時改用
  網頁版用字，並套用翻譯組回覆。
  - 繁中／簡中 11 個 key，例如結束畫面「下一部影片將在 {seconds} 秒後播放」「立即播放」、聊天室「最新留言」、暱稱撞名
    「暱稱已存在」、規格提示「請選擇規格」、商品搜尋「搜尋商品」。
  - 英文／馬來文／印尼文／簡中 94 個值：「直播」馬來／印尼文改 `Langsung`、簡中「留言」改「评论」、暱稱馬來文改
    `nama samaran`、有網頁對應的文字大小寫跟網頁版。
  - 翻譯組回覆後 44 個值：主播標籤「主持人」→「直播主」（en `Streamer`、ms-MY `Penstrim`、id-ID `Streamer`）、加入購物車
    提示「加入成功」、中獎／活動入口朗讀文字「領獎」「活動」、領獎確認提醒句、商品列表標題 en `Sales Products`、補貨按鈕
    en `Restock Update`／`Update Activated`、使用條款 ms-MY `Syarat Penggunaan` 等；聊天室主播名牌在暱稱空白時的
    後備字「主播」→「直播主」。

### Fixed

- SDK 自身譯文 4 條：聯繫商家確認句、加入購物車失敗提示改用全形標點；庫存剩餘（`Tinggal {count} sahaja`）、已加入聊天室
  （`Sudah menyertai`）的馬來文改為較自然的說法。

## [4.30.2] - 2026-10-22

> **Patch（iOS + Android 同發）。** Android 自 `4.30.1` 升級；iOS 同版號 `4.30.2`（iOS 自 `4.30.0` 直接升級，沒有
> `4.30.1`）。只動 `livebuy-reference-ui`（drop-in 像素層）的 `LivebuyWidget`／`LivebuyLiveEntry`；`livebuy`（core）與
> `livebuy-ui` 原始碼零變更，僅隨版號。**無 BREAKING**：既有公開建構式與屬性的 JVM 簽章與 `4.30.1` 相同，用 `4.30.1`
> 編譯好的消費端不必重新編譯。完整敘述見 [`docs/release-notes/v4.30.2.md`](../docs/release-notes/v4.30.2.md)。

### Added

- （無）公開 API 面與 `4.30.1` 相同：入口卡主題等待方法 `runThemeResolution()` 為 `internal`，只供 drop-in
  `LivebuyLiveEntry` 內部呼叫（`rb-android-live-entry-run-theme-resolution-internal`）。

### Changed

- **drop-in `LivebuyWidget` 等待 `configure()` 的上限由約 5 秒延長為約 31.5 秒**（`livebuy-reference-ui`）：等待間隔
  100／200／400／800 ms 後每秒一次，最多 34 次，與 iOS／RN／Flutter 共用同一套排程。首載的判斷條件改為「SDK 實例已建立」
  （`LivebuySDK.currentShopId() != null`），不再等 `/sdk/config` 抓取完成。host 的 `configure()` 晚於 widget 掛載時，
  列表在 configure 後（最慢約 1 秒）自行載入，不必等週期刷新；刷新間隔設 0 也會載入。全部等待失敗時維持原本行為
  （跳過首載、週期刷新照常）。
- **`LivebuyWidget`／`LivebuyLiveEntry` 的主題在 `sdkConfig` 可讀後重新解析**：原本只在掛載時讀一次，未 configure 時
  一直是預設色；現在 configure 完成後改為商家設定的主題色。`LivebuyLiveEntryController.theme` 改為 Compose state
  （setter 為 `private`，公開 getter 不變）。

### Fixed

- `configure()` 晚於 drop-in `LivebuyWidget` 掛載時，列表要等週期刷新（預設 30 秒）才出現、刷新間隔為 0 時永久空白
  （起因見 livebuy-flutter-sdk issue #3）。未經實機驗證。

## [4.30.1] - 2026-10-16

> **Patch（Android-only）。** 只動 `livebuy-reference-ui` 的商品列名稱前標籤量測、**無 BREAKING**、零 public 符號變動；
> iOS 不發，維持 `4.30.0`。完整敘述見 [`docs/release-notes/v4.30.1.md`](../docs/release-notes/v4.30.1.md)。

### Added

- （無）

### Changed

- （無）

### Fixed

- **商品列名稱前標籤在 `MaterialTheme` host 下被截斷**（`livebuy-reference-ui`）：預留框與實際畫字原本用不同字型樣式，
  畫字承接 host 字距後比框寬，長標籤（en「🔥 Almost Sold Out」、ms-MY「🔥 Hampir Habis Dijual」）尾端被裁。現在兩者
  用同一個樣式，並且不承接 host 的行高與字距（對齊 iOS）——標籤完整顯示，也不再隨 host 行高變高。未經真機驗證。

## [4.30.0] - 2026-10-16

> **Minor（iOS + Android lockstep）。** Android、iOS 皆自 `4.29.0` 升級；三模組（`livebuy`／`livebuy-ui`／
> `livebuy-reference-ui`）同版號一起發佈。**Kotlin 源碼面無 BREAKING**——只新增公開符號與尾端有預設值的參數。
> **⚠️ 行為面有變更**（見 Changed）：SDK 請求帶 `lang` 的規則、商家語言新來源、後端 `error_code` 優先判定、advance
> 自動接播會跳過播不了的影片、drop-in 錯誤畫面與加購失敗提示。其中 `error_code`、聊天室原始欄位、`/sdk/config` 的
> `extensions.lang` **要等後端新版上線才生效**（後端尚未部署，舊後端下行為與 `4.29.0` 相同）。完整敘述見
> [`docs/release-notes/v4.30.0.md`](../docs/release-notes/v4.30.0.md)。

### Added

- `LBError.backendErrorCode: String?`（core，公開唯讀屬性）：後端回應的原始 `error_code` 字串（目錄見
  [`docs/migration/backend-error-code.md`](../docs/migration/backend-error-code.md)）。只有可能由後端回應產生的錯誤才有值，
  SDK 本地建構的錯誤一律 `null`。加入購物車失敗時可從 `addToCart` 拋出的錯誤讀到 `spec_required`／`out_of_stock`／
  `purchase_limit_exceeded` 等細項。
- 事件 `SDK_CONFIG_LOAD_FAILED`、`AWARD_CLAIM_RESULT`（失敗時）在後端有給代碼時多帶 `backend_error_code`。
- 聊天室組字（core）：新增公開 `LBChatRawFields`（data class）、`LBChatComposer`（object：`composeText`／`composeName`／
  `composeReply`／`actorDisplayName`／`hostDisplayName`）；`LBPushMsg`／`LBUserMsg`／`LBRushMsg`／`LBWinMsg`／
  `LBPinnedMessage`／`LBComment` 新增 nullable 原始欄位（建構子尾端、預設 `null`）與 `composedText(lang)` 等方法、
  `composedText`／`composedName`／`composedReply` 屬性。`POLL_RECEIVED`／`CHAT_HISTORY_LOADED` 每筆聊天多帶原始鍵
  （後端有送才帶）與 `composed_text`（必要時 `composed_name`／`composed_reply`，一律帶）。新增 overload
  `pollReceivedEventParams(response, lang)`。見 [`docs/migration/sdk-i18n-raw-data.md`](../docs/migration/sdk-i18n-raw-data.md)。
- `VIDEO_STATE_CHANGE` 新增選填參數 `advance_exhausted: true`（見 Changed 的 advance 條目）。
- reference-ui：`CartToastView` 新增 `isError: Boolean = false`；`label` 改為 `String? = null`（依 `isError` 取成功或失敗
  文案，原呼叫碼相容）。

### Changed

- ⚠️ **SDK 請求的 `lang` 改為「host 指定或手機語言對應成功時才帶」**（core）：值有時經 `APIClient` 統一寫入所有
  `/sdk/*` 請求；語言來自商家語言（API `lang`）或 `en` 保底時不帶，由後端改用商城站點語系。加入購物車與加購追蹤回報
  **不再一律帶 `lang`**。`/sdk/config` 與 `/stat` 照舊不帶。語言優先序本身不變。
- ⚠️ **商家語言新增來源 `/sdk/config` 回應的 `extensions.lang`**（core）：`configure` 快取命中、首次取得成功、背景刷新
  成功與 `refreshConfig()` 成功後套用；後端上線後，只開播放器的 host 也可能在 `configure` 後收到 `LANGUAGE_CHANGED`。
- ⚠️ **後端 `error_code` 優先判定**（core）：回應帶頂層 `error_code` 時先用它判斷錯誤種類，整數 `code` 改為 fallback；
  `LBError` 不新增子型別。少數情況錯誤種類會改變，對照見 `docs/migration/backend-error-code.md` 第 5 節。舊後端行為不變。
- ⚠️ **ADVANCE 自動接播（`configure(vodEndBehavior = ADVANCE)`）先檢查下一支能不能播**（core）：依序檢查 `channel.next`
  候選，跳過確定播不了的（找不到影片，或已結束但沒有回放檔的直播）；遇到網路等其他錯誤時照舊切過去。全部播不了時
  停在 `ENDED`，該次 `VIDEO_STATE_CHANGE` 帶 `advance_exhausted: true`，不載入、不呼叫 `onDidAutoAdvance`。預設的
  「重播」行為不受影響。
- **drop-in（reference-ui）收到 `advance_exhausted: true` 時視同沒有下一支，自動關閉播放器。**
- **drop-in 錯誤畫面**：錯誤期間右上角一律為「直接關閉」；錯誤畫面改為攔截下層所有點擊與滑動（`4.29.0` 以前錯誤畫面下的
  商品清單等元件仍點得到）。
- **drop-in 加購失敗改顯示失敗 toast**（紅色圓底 ✕「加入購物車失敗，請稍後再試」，與「已加入購物車」同位置、約 1.8 秒），
  商品明細保持開啟、再按「加入購物車」即重試。明細底部的失敗橫幅與「重試」鈕移除；`ProductDetailSheet` 的
  `addToCartFailed` 參數保留以維持編譯相容，但不再畫任何東西。
- view-model：聊天 feed、toast（含中獎 `win[]`）、回放歷史改用 core 組好的句子（後端未送原始欄位時退回原本的文字）。
- 從 **Java** 直接呼叫上述六個聊天 model 的建構子：因為參數增加，需依新版重新編譯（Kotlin 呼叫端源碼相容）。

### Fixed

- advance 自動接播接到沒有回放檔的已結束直播時卡在錯誤畫面（livebuy-flutter-sdk issue #2）。
- drop-in 錯誤畫面下層元件仍可被點到（livebuy-flutter-sdk issue #2）。

> **驗證範圍**：單元測試與既有 Roborazzi baseline 全數通過（新增 `cart-toast-error.png`）。錯誤畫面關閉與 advance 全部
> 播不了自動關閉已在真機（develop 後端）驗證；加購失敗 toast 未以真實失敗在真機觸發；`error_code`、聊天原始欄位、
> `extensions.lang` 只用手寫假回應測過（後端尚未部署）。

## [4.29.0] - 2026-10-15

> **Minor（iOS + Android lockstep）。** Android、iOS 皆自 `4.28.0` 升級；三模組（`livebuy`／`livebuy-ui`／
> `livebuy-reference-ui`）同版號一起發佈。**文件化的公開 API 無源碼面 BREAKING；另有一條未文件化資源的 ⚠️ BREAKING 移除（見 Removed）**——新增 `LivebuySDK.currentLanguage`、
> `LivebuySDK.addLanguageListener`；兩個 `notifiedSoldOutIds` 保留為 `@Deprecated`。但 **⚠️ 語言行為改變**、
> **⚠️ core AAR 不再帶 78 個 string 資源**、**⚠️ `ChatView` 不再注入售完列**（見 Changed／Removed）。
> **要維持繁中請 `configure(..., lang = "zh-TW")`。** `livebuy-ui` 原始碼零變更，僅隨版號。完整敘述見
> [`docs/release-notes/v4.29.0.md`](../docs/release-notes/v4.29.0.md)。

### Added

- `LivebuySDK.currentLanguage: String`（`livebuy`，`@JvmStatic`；Java `LivebuySDK.getCurrentLanguage()`）：目前生效的
  語言，永遠是 5 語系之一（`zh-TW`／`zh-CN`／`en`／`ms-MY`／`id-ID`）；`configure` 之前也可讀（手機語言，不支援時為
  `en`），不拋例外。
- `LivebuySDK.addLanguageListener(listener: (String) -> Unit): () -> Unit`（`livebuy`，`@JvmStatic`；Java 參數
  `Function1<String, Unit>`、回傳 `Function0<Unit>`）：目前語言**實際改變**時以 main Looper 非同步、依訂閱順序通知；
  不需要也不影響 host 的 `setEventListener`；訂閱時不重播目前值；`configure()` 前也可呼叫。回傳的 lambda 用來取消訂閱，
  可重複呼叫；單一 listener 拋例外會記 log 並繼續通知其他人。
- reference-ui 自帶五語系字串表（134 key＝iOS 133＋Android 獨有 1，譯文與 iOS 逐字一致），依
  `LivebuySDK.currentLanguage` 顯示，語言改變時 Compose 自動重繪（含 contentDescription、直播預告的月日格式）。
- 執行中跟隨系統語言／Android 13 per-app 語言變更（`livebuy`）：`configure` 之後在 application context 註冊
  `ComponentCallbacks`，系統語言改變（app 未被結束）時重新取樣，結果改變才派發；host 指定語言時不受影響。

### Changed

- ⚠️ **語言優先序改為 host（`configure(lang=)`／`setLanguage`）> 手機系統語言（屬 5 語系才採用）> API `lang` > `en`**
  （`livebuy`）。舊版 Android 實際上是「沒指定就固定 `zh-TW`」（API `lang` 層沒接上、不看手機語言）。系統語言對應
  規則與 iOS 相同（`zh-Hant`／TW／HK／MO → `zh-TW`；`zh-Hans`／CN／SG／裸 `zh` → `zh-CN`；`en*`／`ms*`／`id*`、`in*`
  各自對應）；`configure(lang=)` 傳入不支援的值改為視同未設定。
  **影響**：沒指定語言的 host，手機是英文／馬來文／印尼文的觀眾會看到該語言；手機語言不在 5 語系（例如日文）、
  且後端沒給 `lang` 的觀眾，會看到 **en**（舊版是 zh-TW）。⚠️ 後端 `/sdk/*` 目前尚未回傳 `lang`，API `lang` 這層
  實際永遠是空的。**要維持繁中請 `configure(..., lang = "zh-TW")`。**
- API `lang` 接上（`livebuy`）：`LivebuyWidgetCore` 載入第一頁時，把 `/sdk/widget` 回應的 `lang` 寫入語言來源（對齊
  iOS）；headless 單次 `LivebuySDK.fetchWidget` 仍不寫入任何全域狀態。
- ⚠️ **drop-in（reference-ui）文案跟著目前語言顯示**：以前所有文案寫死繁中；現在依上述優先序顯示 5 語系之一。
  字串表缺 key 時依序退回「目前語言 → `en` → key 本身」；收到不在 5 語系的語言碼（或讀不到語言來源）視為 `en`。
- ⚠️ **`LANGUAGE_CHANGED` 改為「目前語言實際改變才派發」**（`livebuy`）：`setLanguage` 設成目前已生效的語言不再派發；
  新增 API `lang` 到達、`configure`、執行中系統語言變更三種來源。SDK 內部重繪 broadcast `tv.livebuy.sdk.LOCALE_CHANGED`
  同樣只在實際改變時送出。保底改 `en` 後，`from` 可能是 `en`。依賴事件次數或來源的 host 請改以 `params.to` 為準、可重入。
- ⚠️ **加入購物車（`POST /sdk/video/addcart`）與追蹤回報（`/sdk/video/addcart/track`）送出的 `lang` 跟著新優先序**
  （`livebuy`）。後端只用它決定回應 message 語言，以及訪客加購且沒有暱稱時推給同場觀眾的購買通知名稱（「有人」／
  `Someone`／`Seseorang`）。不影響建單、價格、庫存。
- zh-TW 文案 2 處統一為 iOS 寫法（`livebuy-reference-ui`）：領獎失敗提示「若持續發生請聯繫客服」→「若持續發生，請聯繫
  客服」（`win_fail_notice`）；暱稱設定一般錯誤「發生錯誤，請稍後再試」→「暱稱設定失敗，請稍後再試」
  （`nickname_retryable_error`）。
- 中獎／活動入口的無障礙語意（`livebuy-reference-ui`）：改宣告 `Role.Button`，且 TalkBack 只念 label（「查看中獎」／
  「參加活動」），不再接著念底部「領獎」／「活動」文字（對齊 iOS `Button`＋`accessibilityLabel`）。像素不變。

### Removed（⚠️ BREAKING）

- ⚠️ **core AAR（`tv.livebuy:livebuy`）不再帶 78 個 string 資源**：刪除 `res/values{,-en,-zh-rCN,-ms-rMY,-id-rID}/strings.xml`，
  並移除 internal 查字 `LBLocalization.getString`。這些資源從未文件化，但 Android library 沒有 `public.xml` 時資源預設
  public；host 若在程式寫 `tv.livebuy.sdk.R.string.<key>` 或在 XML 寫 `@string/<key>` 引用它們，會編譯失敗——請改用
  自己的字串。附帶好處：host 自己的同名 string（如 `share`、`back`）不再和 core 資源合併衝突。被移除的 key：
  `video_live`, `video_film`, `video_replay`, `replay_tag`, `video_unmute`, `skip_start`, `subtitle_open`,
  `subtitle_close`, `no_subtitle`, `replay`, `play_now`, `next_timeout`, `back`, `share`, `goods`, `goods_search`,
  `goods_intro`, `goods_intro_more`, `goods_other`, `goods_no`, `hot_selling`, `almost_sold_out`, `sold_out`,
  `select_spec`, `number`, `surplus`, `surplus_min`, `add_cart`, `add_cart_to`, `show_cart`, `await_add`, `awaited`,
  `subscribe_btn`, `subscribed`, `contact_shop`, `video_desc`, `video_message`, `powered_livebuy`, `go_diversion`,
  `go_diversion_tip`, `guide_bag`, `guide_bag_msg`, `comment_tit`, `comment_holder`, `comment_send`, `comment_new_btn`,
  `back_live`, `live_price`, `live_end`, `live_end2`, `live_time`, `live_desc`, `live_info`, `notice`, `comment_top`,
  `video_toshop`, `video_tochat`, `customer_service`, `guest_name_edit`, `guest_comment`, `guest_name_tip`, `guest_name`,
  `guest_existing`, `guest_sub`, `sold_out_soon`, `introducing`, `goods_restock_notice`, `goods_restock_noticed`,
  `goods_restock_success`, `goods_restock_cancel`, `unlimited`, `subscribe`, `activity_user_purchased`,
  `activity_user_joined`, `activity_user_won`, `chat_requires_login`, `not_live`, `rate_limited`。
  SDK 內部錯誤碼字串（如 `guest_existing`）逐字不變；使用者可見的錯誤文案改由 reference-ui 字串表負責。
- ⚠️ **`ChatView` 售完自動注入移除**（`livebuy`）：以前商品售完時會往聊天訊息緩衝塞一列寫死英文的
  `"<商品名> - sold out"`，可經 public 的 `LivebuyPlayerView.chatMessages`／`chatView.messages`／
  `chatView.onMessagesUpdated` 讀到（任何內建畫面都沒顯示它）；現在不再產生。依賴這列的 host 請改用商品資料
  （輪詢結果中各商品的 `soldOut` 旗標由 0 變 1）自行判斷。`ChatView.notifiedSoldOutIds`、`LivebuyPlayerView.notifiedSoldOutIds` 改為
  `@Deprecated`（SDK 不再讀寫，原始碼相容），下個 major 移除。

### Fixed

- 中獎入口補上 `contentDescription`（`livebuy-reference-ui`，`win_entry_a11y`「查看中獎」，隨語言切換）：以前 TalkBack
  讀不出這顆按鈕的用途。

> **驗證範圍**：單元測試（語言優先序純函式、listener 註冊表、Robolectric 執行中切換語言、字串表完整性／與 iOS 逐字
> 對照、`R$string` 不含舊 key、`errorCode` 值鎖定、入口 semantics）與 Roborazzi baseline 通過（僅重錄 `win-claim-fail`
> 一張，因 zh-TW 文案多一個全形逗號）。**未經真機驗證**——各系統語言冷啟動、執行中改系統語言／per-app 語言（尤其
> Android 12 以下 AppCompat 模擬）、TalkBack 念法待實機確認（見 `docs/release/v4.29.0-e2e-checklist.md`）。

## [4.28.0] - 2026-10-14

> **Minor（iOS + Android lockstep）。** Android、iOS 皆自 `4.27.0` 升級；三模組（`livebuy`／`livebuy-ui`／
> `livebuy-reference-ui`）同版號一起發佈。**源碼面無 BREAKING**——新增帶預設值的 `configure(vodEndBehavior =)` 參數與
> `LBVodEndBehavior`，原呼叫碼不必改；但 **⚠️ 預設播完行為改變**（見 Changed）。`livebuy-ui` 原始碼零變更，僅隨版號。
> 完整敘述見 [`docs/release-notes/v4.28.0.md`](../docs/release-notes/v4.28.0.md)。

### Added

- `LBVodEndBehavior { LOOP, ADVANCE }`（`livebuy`）：VOD／回放（`liveStatus != 1`）自然播完時的全域行為。`LOOP`＝重播當前
  影片（預設）；`ADVANCE`＝舊行為（有下一支就接續、沒有就停在 `ENDED`）。直播（`liveStatus == 1`）結束不受影響。
- `LivebuySDK.configure(...)` 參數列尾端新增 `vodEndBehavior: LBVodEndBehavior = LBVodEndBehavior.LOOP`；新增唯讀
  `LivebuySDK.currentVodEndBehavior()`。設定值只存在記憶體（不寫 `SharedPreferences`），每次 `configure` 以傳入值或預設
  `LOOP` 覆寫。

### Changed

- ⚠️ **VOD／回放播完的預設行為改為重播當前影片**（`livebuy`）：以前有下一支會自動接續（`load` 下一支、invoke
  `onDidAutoAdvance`）；沒有下一支但有 `hot` 時會進結束畫面倒數。現在預設回到開頭重播，有無下一支皆然。重播時
  `playerState` 仍會先發一次 `ENDED`、再回到 `PLAYING`；不 `load`、不 invoke `onDidAutoAdvance`、不起結束畫面倒數、不重發
  `VIDEO_OPEN`／stat `video_pv`。**要維持舊行為請傳 `configure(..., vodEndBehavior = LBVodEndBehavior.ADVANCE)`。**
  有監聽 `ENDED` 的 host 注意：預設下每播完一輪都會收到一次。
- ⚠️ **`ADVANCE` 下非直播播完、沒有下一支時一律停在 `ENDED`**（`livebuy`）：以前只要 `hot` 非空就會進
  `END_SCREEN_SHOWN` 並倒數；現在不論 `hot`，與 iOS 一致。直播結束仍進結束畫面。headless host 若依 `END_SCREEN_SHOWN`
  畫 VOD 的結束畫面，這個情境不會再收到它。
- ⚠️ **`ADVANCE` 下 VOD／回放播完且沒有下一支時，drop-in 播放器會自動關閉**（`livebuy-reference-ui`）：`ENDED` 持續約
  400ms 後關閉（走既有關閉出口：有 `onDismiss` 就呼叫它，否則 unload），不論有無 `hot`。以前一般 VOD 只有在 `hot` 非空
  （core 進結束畫面）時才關閉，`hot` 為空時停在最後一幀。**已結束直播的回放也一樣關閉，不再顯示「直播已結束」結束畫面。**
  `LOOP` 與直播結束不會關閉。舊的 `ObserveVodEndScreenAutoClose`（以結束畫面是否出現判斷關閉）已移除——它屬
  `internal`，不影響公開 API。

### Fixed

- （無）

> **驗證範圍**：單元測試以 fake 播放引擎驗證呼叫順序；**未經真機驗證**——ExoPlayer 播完 → `seekTo(0)` → `play()` 的銜接
> 順暢度、重播時背景音樂 session／PiP 的表現，以及 400ms 關閉的實際觀感都待實機確認。

## [4.27.0] - 2026-10-03

> **Minor（iOS + Android lockstep）。** Android 自 `4.26.2`、iOS 自 `4.26.0` 升級，兩端重新對齊同號。只動
> `livebuy-reference-ui`；**無 BREAKING**——`StartScreenView` 等 composable 新增帶預設值的 `sheetsPresented` 參數（原呼叫碼
> 不必改）。`livebuy`（core）與 `livebuy-ui` 原始碼零變更，僅隨版號。完整敘述見
> [`docs/release-notes/v4.27.0.md`](../docs/release-notes/v4.27.0.md)。

### Added

- `StartScreenView`／`MomentsOverlayView` 新增 `sheetsPresented: Boolean = false`（`livebuy-reference-ui`）：為 `true` 時不畫
  「略過介紹」鈕。

### Changed

- （無）

### Fixed

- **開場影片播放中打開商品面板，「略過介紹」鈕仍顯示在面板上方**（reference-ui）：依設計稿層級（商品面板高於略過鈕），
  任一商品面板開著時隱藏略過鈕，關閉後恢復。未用有開場影片的頻道實測、未經真機驗證。

## [4.26.2] - 2026-10-03

> **Patch（Android-only）。** 只動 `livebuy-reference-ui` 的圖示外觀、**無 BREAKING**、零 public 符號變動；iOS 不發，
> 維持 `4.26.0`。完整敘述見 [`docs/release-notes/v4.26.2.md`](../docs/release-notes/v4.26.2.md)。

### Added

- （無）

### Changed

- （無）

### Fixed

- **錯誤畫面「找不到這部影片」的圖示與設計稿不符**（`livebuy-reference-ui`）：原與連線錯誤共用斷線 wifi 圖示，改為
  設計稿的放大鏡加驚嘆號。文字、按鈕、行為不變。未經真機驗證。

## [4.26.1] - 2026-10-02

> **Patch（Android-only）。** 純 consumer 規則變更、**無 BREAKING**、零 public 符號變動、零執行期程式碼變更；iOS
> 不發，維持 `4.26.0`。完整敘述見 [`docs/release-notes/v4.26.1.md`](../docs/release-notes/v4.26.1.md)。

### Added

- （無）

### Changed

- （無）

### Fixed

- **縮碼 host 未自行補 WorkManager／Room keep 規則時啟動即崩潰**（`livebuy`）：
  `NoSuchMethodException: androidx.work.impl.WorkDatabase_Impl.<init> []`。AAR 的 consumer 規則新增三條 keep
  （`RoomDatabase` 與 `InputMerger` 子類別的無參數建構子、`ListenableWorker` 子類別的
  `(Context, WorkerParameters)` 建構子），host 不必再為 Livebuy SDK 寫任何 keep 規則。以預設設定的 Flutter
  release build 在模擬器做過改前崩潰／改後正常的對照；未經真機驗證。

## [4.26.0] - 2026-10-02

> **Minor（iOS + Android lockstep）。** 上架審查相關批次。**零公開符號移除／改簽章**；
> `livebuy-reference-ui` 新增一個相依並有行為變更（見 Changed）。完整敘述見
> [`docs/release-notes/v4.26.0.md`](../docs/release-notes/v4.26.0.md)。

### Added

- **R8 consumer 規則**（`livebuy`）：AAR 自帶 Gson 反射目標的 keep 規則（收窄到實際被反射的型別）與
  `-dontwarn okhttp3.**` / `-dontwarn okio.**`，host 自動套用、不必自己寫。
- **drop-in 容器自行處理系統邊距**（`livebuy-reference-ui`）：`LivebuyPlayer`／
  `CollapsibleLivebuyPlayer`／`LivebuyLiveEntry` 的 chrome 避開狀態列／導覽或手勢列／cutout／鍵盤，
  影片與背景滿版；host 已處理時不重複套用。

### Changed

- ⚠️ **新增相依 `com.github.bumptech.glide:glide:4.16.0`**（`livebuy-reference-ui`）：遠端靜態圖改由
  Glide core 載入（`HttpURLConnection`，**不帶 OkHttp**；無全域 Glide 設定）——依顯示尺寸降採樣、
  記憶體＋磁碟快取、離開畫面即取消。移除手刻載入器與 8 MB bitmap 快取。
- ⚠️ **`LivebuyPlayerHostActivity` 在所有 API level 啟用 edge-to-edge**（透明系統列＋淺色圖示）。嵌在
  host Activity 內的 composable 不改 host 的系統列外觀。
- 商品圖預取改為只預取「介紹中」商品卡縮圖尺寸；其他尺寸的表面首次顯示由磁碟快取解碼，會看到一次淡入。

### Fixed

- **host 開 R8 且未自行補 `tv.livebuy.**` keep 規則時 API 解析全部失效**（`livebuy`）：`4.25.1` 及更早
  版本的 AAR 沒有自帶 Gson 反射目標的規則，DTO 會被 R8 整個移除；本版隨 consumer 規則修正。已依整合
  文件補過 `-keep class tv.livebuy.** { *; }` 的 host 原本就不受影響。`androidx.work.**` /
  `androidx.room.**` 規則請維持。
- **真實 IVS 下 host 開 R8 建置失敗**（`Missing class okhttp3.*`）。

## [4.25.1] - 2026-09-30

> **Patch（Android-only）。** 純 bug fix、**無 BREAKING**、零公開符號移除／改簽章；iOS 不發，維持 `4.25.0`。完整敘述見
> [`docs/release-notes/v4.25.1.md`](../docs/release-notes/v4.25.1.md)。

### Added

- （無；新增的 `onCartLoginGatePresentedChange` / `cartLoginGatePresented` 皆為 `livebuy-reference-ui`
  內部接線用的帶預設值可選參數，既有呼叫端源碼相容。）

### Changed

- （無）

### Fixed

- **drop-in 主動加購閘不再疊出兩個「請先登入」**（`livebuy-reference-ui`）：商品面板 cart 登入閘正在
  畫面上時，gap-surface 的 `AuthGateModal(cartAdd)` 讓位並消耗殘留 authGate；cart 閘不在畫面上
  （按「稍後再說」後再點、外部 widget／headless 訪客）時 gap modal 仍顯示。已知取捨：被動 401 時序
  gap modal 可能閃現約一格才讓位；未經真機驗證。

## [4.25.0] - 2026-09-29

> **Minor（iOS + Android lockstep）。** 自 `4.24.0`（Android-only）以來唯一產品變更；與 iOS 重新對齊同號。純新增、**無 BREAKING**。完整敘述見
> [`docs/release-notes/v4.25.0.md`](../docs/release-notes/v4.25.0.md)。

### Added

- **drop-in 主動加購登入閘帶 `retry_token`**（template）：`requireLoginForAddToCart` 為 true 且訪客
  點加購時，drop-in 先註冊「登入後重跑同一次加購」的 closure，再派發
  `AUTH_REQUIRED(trigger_action="cart_add")` 並帶 `retry_token`。host 登入後呼叫
  `retryPendingAction(token)` 重跑同一次加購；放棄則 `discardPendingAction(token)`。SDK 仍不自動
  replay。被動接（後端回空 `buy_no`）、`comment_send`、`subscribe` 的 token 行為不變。

### Changed

- 無公開符號變更（新增的注入點皆 internal；所用 public API 早已於 iOS `4.23.0` / Android `4.24.0`
  出貨）。既有 listener 不讀 `retry_token` 即無感。

### Fixed

- （無）

## [4.24.0] - 2026-09-29

> **Minor（Android-only）。** 自 `4.23.0` 以來唯一產品變更：Android 補齊登入後明確重試機制
> （parity iOS `4.23.0`）。**⚠️ 含 1 項行為變更**（`subscribe` 不再自動 replay，非源碼破壞、
> 零公開符號移除），詳見下方 Changed。完整敘述見
> [`docs/release-notes/v4.24.0.md`](../docs/release-notes/v4.24.0.md)。

### Added

- **登入後明確重試機制**（core，parity iOS）：`LivebuySDK.registerPendingRetry(action): String` /
  `retryPendingAction(token): Boolean` / `discardPendingAction(token)`。`AUTH_REQUIRED` 事件在
  `cart_add`（被動接）/ `comment_send`（被動與主動）/ `subscribe` 各派發點帶 `retry_token`；host
  登入後呼叫 `retryPendingAction(token)` 以相同引數重呼叫原入口。無時間上限、一次性、`clearUser()`
  清空、`setUser()` 不自動觸發；player 卸載時 discard 自己註冊的 token。
  `dispatchAuthRequired(...)` 新增選填參數 `retryToken: String? = null`（附加在 `position` 之後，
  源碼相容）。

### Changed

- **⚠️ 行為變更（非源碼破壞）**：`subscribe` 被攔下（`AUTH_REQUIRED`）後，`setUser(...)` **不再於
  30 秒內自動 replay** 該事件（刪除內部 `PendingAuthStore` / `triggerAuthRequired`，皆非 public）。
  **Host 遷移**：收到 `AUTH_REQUIRED` 時保存事件 params 的 `retry_token`，登入完成後自行呼叫
  `LivebuySDK.retryPendingAction(token)`。舊機制只會再發一次 `AUTH_REQUIRED` 通知、並不真的重試
  訂閱，實務影響低；`cart_add` / `comment_send` 原本就不自動 replay，不受影響。

### Fixed

- `LBEvent.AUTH_REQUIRED` KDoc 與 event registry 描述原寫「僅 iOS，Android 無 `retry_token`」，與
  實際行為不符，已更正。

## [4.23.0] - 2026-09-25

> **Minor。** 自 `4.22.0` 以來累積 9 個相關 commit，歸為 5 個主題（無中獎自動加購登入閘，
> iOS-only）。**零 BREAKING**——本版對應的 iOS 那項行為性 BREAKING（`subscribe` 登入後重試
> 機制變更）Android 本批次無對應 change，不影響 Android。完整敘述見
> [`docs/release-notes/v4.23.0.md`](../docs/release-notes/v4.23.0.md)。

### Added

- **AUTH_REQUIRED 覆蓋率補齊**（core，parity iOS）：`cart_add` 被動接的 `AUTH_REQUIRED`
  payload 補齊 `video_id`；`comment_send` 的 `ChatRequiresLogin` 401 現在也 dispatch
  `AUTH_REQUIRED`（既有錯誤管道保留不變）；`comment_send` 新增對稱的 opt-in 主動擋
  `configure(requireLoginForCommentSend:)`（預設 `false`）；新增
  `LivebuySDK.dispatchAuthRequired(triggerAction:videoId:productId:)` public 方法，讓
  `livebuy-ui` module（及未來呼叫方）可主動觸發 `AUTH_REQUIRED`——`cart_add` 主動擋
  （`DefaultPlayerTemplate.addToCart()`）現在會呼叫它，讓純 headless host 也能收到通知；
  新增 opt-in 旗標 `configure(requireLoginForAwardClaim:)`——**本版內新增又於同一批次內
  移除**，最終未對外發布過（見下方「移除」段），不影響本版最終行為。**注意**：iOS 同批次
  額外新增的「登入後明確重試」機制（`registerPendingRetry`/`retryPendingAction`/
  `discardPendingAction`）與 `subscribe` 遷移，**Android 本批次尚未落地**（無對應
  change，非遺漏——刻意分階段順序，iOS 先行、Android 待後續獨立批次）。
- **播放器初始 seek**（core + reference-ui，`player-load-initial-seek`，parity iOS）：
  `load(videoId, startAt)` 新增可選初始 seek 秒數參數，讓 host 從商品頁直接打開指定影片並
  跳到指定時間點。只對主內容生效（intro-aware，等 intro 播完才套用）、直播靜默丟棄、每次
  `load()` 呼叫覆蓋殘留值、一次性套用後即清空。drop-in 容器 `LivebuyPlayerConfig` 新增對應
  欄位 `initialSeekSeconds`，只在容器首次建立套用，換片路徑不套用。
- **事件補播放進度**（core，`event-progress-timestamp`，parity iOS）：帶 `video_id`-shaped
  key（`video_id`/`from_video_id`/`to_video_id`）的通知事件，additive 新增 `position`
  （`Double`，秒）欄位。`VIDEO_SWITCH` 為特例，帶的是切換前 FROM 影片的最後位置。純加法，
  不影響既有 key／值／派發時機／攔截語意。
- **輪播/影音商城 widget 首次載入佔位**（template + reference-ui，parity iOS）：
  `LBWidgetContent` 新增衍生欄位 `isLoading`；`CarouselView`/`VideoShopGridView` 首次
  載入時顯示品牌 loading 動畫佔位，取代先前完全無佔位、資料一到才彈出完整高度造成的版面
  跳動；確認為空清單時整個 widget 不渲染。turnkey `LivebuyWidget` 容器另用可靠的
  `loadAttempted` 訊號驅動（因既有 notify 時機架構限制，單純依賴 `isLoading` 在生產路徑
  上觀察不到 `true`）；`WidgetOverlayView` 手動組裝入口目前仍受此限制，是已知、誠實記錄
  的殘留缺口（不影響 turnkey host）。
- **輪播 widget header 列新增 `showsHeader` opt-out 開關**（reference-ui，parity iOS）：
  `LivebuyWidgetConfig.showsHeader`（預設 `true`，行為不變）。

### Removed

- **移除從未發布過的 `requireLoginForAwardClaim`**（`award-claim-login-gate` 退場，parity
  iOS）：這個旗標在本批次內新增又移除，最終未曾出現在任何已發布正式版本，退場不構成對外
  breaking change。

## [4.22.0] - 2026-09-23

> **Minor。** 自 `4.21.2` 以來累積 43 個相關 commit，歸為 6 個分類，其中 5 個涉及 Android
> （開場影片乾淨模式全面重做、直播結束畫面顯示真實時長、直播結束引擎偵測缺口、直播預告乾淨模式
> 訂正、結束畫面倒數計時器安全網）。**零公開 API BREAKING**。完整敘述見
> [`docs/release-notes/v4.22.0.md`](../docs/release-notes/v4.22.0.md)。

### Added

- **直播結束畫面顯示真實直播時長**（core + template + reference-ui）：`LBPlayerMomentState`
  新增 `liveDurationSeconds: Int?`（來源 `StatContextStore.liveTime(videoId)`），經 view-model
  層遞送，`EndScreen` 空狀態的「直播時長：」行終於能顯示真實值（原永遠 `--:--:--` fallback）。
  `null` 情境（VOD / 尚無資料 / `enableStatReporting == false`）維持既有 fallback 不變。
- **開場影片（intro MP4）乾淨模式展開進度條改為完全可互動**：可暫停/播放、可拖曳 seek（原為
  唯讀展示）。`togglePlayPause()` / `seek()` / `seekBy()` / 進度回報皆補齊 intro 播放期間的
  正確路由；乾淨模式同時隱藏右下角略過鈕。

### Fixed

- **直播結束由播放引擎（IVS）偵測到時，先前不會晉升結束畫面子狀態**（更嚴重：`next`/`hot`
  皆空時永遠卡在 `ENDED`）：真機/模擬器對真實直播實測發現，若引擎自己偵測到串流終止（早於 5
  秒輪詢偵測 `live_end==1`），`handleEngineEnded()` 未 unconditionally 晉升 `END_SCREEN_SHOWN`；
  比照既有輪詢路徑行為修正。
- **直播預告（awaitingLive）單擊訂正為完全不觸發乾淨模式**：上一批誤把使用者原始回報當作「單擊
  沒反應是 bug」實作成「單擊觸發乾淨模式」，事後澄清這其實描述的是期望行為——直播預告本就不該
  支援乾淨模式，本輪整段訂正回正確方向。
- **開場影片乾淨模式展開進度條拖動放開後失去與播放進度同步**：重置邏輯原本只依賴監看
  `isExpanded` 變化，但開場呼叫端永遠不會觸發這個變化，導致拖曳一次後畫面永久卡死；改為手勢
  放開當下直接重置。
- **開場影片乾淨模式展開進度條播放/暫停按鈕熱區加大**：改用自訂 `Layout` 包裝，視覺
  byte-identical、不與進度條軌道觸控範圍重疊。
- **VOD 播畢自動續播倒數計時器在 View detach 時未被安全網停止**：`EndScreenView` 的裸
  `Handler.postDelayed` 自我重新排程倒數，`onDetachedFromWindow()` 先前未呼叫
  `stopCountdown()`（僅 JS 端主動 `unload()` 才會停），RN host 卸載時若剛好遇上既有的
  ref-清空時序缺陷，會導致對已卸載 View 的殭屍回呼；現在無條件在 detach 時停止倒數。

## [4.21.2] - 2026-09-21

> **Patch.** 自 `4.21.0` 以來累積 2 個 Android 相關 commit（`4.21.1` 版號被上一輪 iOS-only
> patch 使用，Android 當時零改動）。兩顆皆為純 bug fix，**零 BREAKING**。完整敘述見
> [`docs/release-notes/v4.21.2.md`](../docs/release-notes/v4.21.2.md)。

### Fixed

- View-mode（RN / Flutter 的 Android bridge 皆走此路徑）的
  `LivebuyPlayerView.notifyPictureInPictureModeChanged` 補齊四端統一事件 `PIP_STATE_CHANGE`
  的 emit，收斂成單一發送點；`LivebuyPlayerActivity` 移除原本的重複 dispatch。
- 播放器卸載時補上 API 31+ 系統 auto-enter PiP 的配對解除（`ArmAutoPiP`），修好「關閉播放器
  按 Home 鍵會把 host App 當下畫面塞進 PiP」的缺口。

## [4.21.0] - 2026-09-19

> **Minor.** 自 `4.20.0` 以來累積 59 個相關 commit（4 個屬於上一輪 v4.20.0 發版收尾、2 個純
> 治理/記錄文件，不計入本檔；其餘 53 個歸為 7 個分類，Android 相關 11 個獨立行為）。主軸是
> 四輪 design（R45/D8/R46/R47）視覺批次四端落地、商品明細/MiniCart 原價劃線色票與呈現
> parity 收尾、IVS 直播引擎新增 opt-in TextureView 輸出模式，以及一批內部清理。**零
> BREAKING**。完整敘述見 [`docs/release-notes/v4.21.0.md`](../docs/release-notes/v4.21.0.md)。

### Added

- **MiniCartPeek 原價劃線渲染**（reference-ui，`originalPriceShow`）：同 iOS，parity
  iOS/RN/Flutter 已完成，四端全數完成。
- **IVS 直播引擎新增 opt-in TextureView 輸出模式**（core，`LBLiveVideoSurfaceMode`）：
  `IvsPlaybackEngine` 新增設定，host 可 opt-in 切換直播畫面輸出為 `TextureView`；預設維持
  既有 `SurfaceView`，零行為變化。純加法（新 enum + 新屬性）。

### Fixed

- **Design R45/D8/R46/R47 四輪視覺批次**（reference-ui）：同 iOS，商品列表 row 排版重分組
  + 折扣百分比改用 `FlowRow`、grid 原價改用 `FlowRow` 換行、雙擊快進/快退半螢幕漸層、
  `AddToCartSheet` 價格垂直堆疊。
- **商品明細 sheet 原價劃線色票統一 `#A0A0A0`**（reference-ui）：同 iOS，四端全數完成。
- **內部清理**（core）：刪除已無呼叫點的 PiP surface detach/reattach 孤兒方法；修正
  `PowerProfileManagerTest` 的 GC 弱引用測試缺陷。皆無 host 可見行為變化。

## [4.20.0] - 2026-09-17

> **Minor.** 自 `4.19.0` 以來累積 54 個相關 commit（Android 8 個獨立行為，5 個主題；其餘為
> iOS 專屬/RN/Flutter 自身獨立進行中的批次/上一輪發版收尾/純治理文件與調查筆記，不計入本檔）。
> 主軸是 VideoInfoSheet 三態文案改版、商品名稱前標籤換行擠壓修正、結束畫面關閉鈕修正，以及
> VOD/回放拖曳 seek 精確度優化。**淨零 BREAKING**（一組同日 introduce+revert 的 BREAKING
> 配對完全抵銷）。完整敘述見 [`docs/release-notes/v4.20.0.md`](../docs/release-notes/v4.20.0.md)。

### Added

- **VideoInfoSheet 三態文案改版**（reference-ui，design R44）：同 iOS。
- **VOD/回放拖曳 seek 精確度優化**（core + template + reference-ui，`beginScrub`/
  `endScrub`）：`PlaybackEngine` 新增拖曳態 seek 精確度提示方法，拖曳中切換
  `SeekParameters.CLOSEST_SYNC`、放開立即恢復 `EXACT`，已接上原生拖曳手勢。過程中一度全域
  套用 `CLOSEST_SYNC` 造成音畫不同步偽影，已同日撤回，淨效果完全抵銷，不構成淨 BREAKING。

### Fixed

- **商品列名稱前標籤換行擠壓修正**（reference-ui，design R39）：同 iOS，改用
  `InlineTextContent`。
- **結束畫面顯示期間右上角鈕固定為直接關閉**（reference-ui）：補齊 iOS/RN 已有的既有行為
  parity。

## [4.19.0] - 2026-09-13

> **Minor.** 自 `4.18.0` 以來累積 18 個相關 commit（Android 3 個獨立行為，皆與 iOS 共同；
> 其餘為 RN/Flutter 自身獨立進行中的批次與 1 個純治理文件 commit，不計入本檔）。主軸是
> 加購前本地攔截未登入使用者（新全域設定）、`CART_ADD_REQUEST` 事件補回傳加購數量，以及
> 標記一個從未被使用的加購批次結帳模式為 deprecated。**零 BREAKING**。完整敘述見
> [`docs/release-notes/v4.19.0.md`](../docs/release-notes/v4.19.0.md)。

### Added

- **加購前本地攔截未登入使用者**（core，`requireLoginForAddToCart`）：新增全域設定
  （default `false`，additive），開啟後未登入使用者呼叫加購會被本地攔截（不打
  `/sdk/video/addcart`），呈現既有登入閘 UI，同 iOS。
- **`CART_ADD_REQUEST` 事件補回傳加購數量**（core，`num`）：additive 新增欄位，值為呼叫
  `addToCart` 時實際傳入的數量，含獎品自動加購路徑，同 iOS。

### Deprecated

- **`addToCart` 的 `ids`（批次結帳模式）標記淘汰**（core）：查證零呼叫端使用，且未經核實
  對現行後端可用；加 doc comment 說明，預告下一個四端同步的 major 版本移除。零執行期行為
  改變，同 iOS。

## [4.18.0] - 2026-09-11

> **Minor.** 自 `4.17.0` 以來累積 169 個 commit（Android 15 個獨立行為——含發版準備期間
> 追加的「靜音偏好跨 App session 持久化」與「回放聊天室隱藏公式補上 subtitleAvailable
> 防禦性判斷」兩批，另 1 個純測試 baseline 補件 commit 與 2 個支援性/Example-only commit
> 不計入本檔）。**含 2 項
> ⚠️ BREAKING**：CC 字幕鈕圖示重新設計（design R42，與 iOS 相同——本檔訂正上游 change
> proposal 自身遺漏的 BREAKING 標記，行為與 iOS/RN/Flutter 一致）、現正直播 pill 預設
> 改為開啟並自動帶入 shopId（僅 Android，iOS 已在 v4.17.0 落地同款翻轉）。版號對齊 iOS SDK
> `v4.18.0`（兩端 lockstep）。內部 `versionName`（`X-SDK-Version`）不變。iOS 對照見
> [`livebuy-ios-sdk/CHANGELOG.md`](../livebuy-ios-sdk/CHANGELOG.md#4180---2026-09-11)。完整
> 敘述見 [`docs/release-notes/v4.18.0.md`](../docs/release-notes/v4.18.0.md)。

### Added

- **主播斷線重試耗盡後的確認式恢復**（core）——同 iOS：既有 5 秒 goods-poll 或 20 秒
  channel-refresh 任一確認頻道仍在線即自動重新載入。
- **靜音偏好跨 App session 於 Player instance 重建後持久化**（core）——同 iOS：新增
  process-wide、純記憶體的 `MutePreferenceStore`，讓關閉播放器再重新開啟的新 instance
  沿用使用者剛設定的靜音偏好；新增 public `isMuted` getter，供 host / template 層查詢
  目前實際的靜音狀態。

### Changed

- **開場片播放期間 `setMuted` 現在會延續到主播放**（core）——同 iOS：反轉先前「intro
  交棒不延續」的規則（`play` / `pause` 不受影響，仍不延續）；開場片本身也改為一律套用
  目前的 `userMuted`。
- **⚠️ BREAKING — CC 字幕鈕圖示重新設計**（design R42，reference-ui）——同 iOS：反轉既有
  「不可用時整個省略 pill」的 MUST 規則，改為恆渲染 + 點擊顯示自動消失 tooltip。
- **⚠️ BREAKING（僅 Android）— 現正直播 pill 預設改為開啟並自動帶入 shopId**：新增
  `showsLiveNowPill: Boolean = true`（預設 on），`shopId == null` 時改用
  `LivebuySDK.currentShopId()` 自動解析。任何已 `configure(shopId = ...)` 且未手動設定
  `LivebuyPlayerConfig.shopId` 的 host，升級後會開始看到這顆 pill；想維持舊行為設
  `showsLiveNowPill = false`。iOS/RN/Flutter 已在更早版本完成同款行為，不受本項影響。
- **字幕疊層改為對齊設計稿的窄框內水平置中**（reference-ui）：VOD/回放不同 right inset，
  並在回放開字幕時隱藏聊天室。
- **`LivebuyLiveEntry` 浮動入口卡隱藏觀看人數徽章**（reference-ui）。
- **最低 compileSdk 需求提升至 35**（`livebuy` / `livebuy-ui` / `livebuy-reference-ui` /
  `shophost`）：配合 media3 依賴從 1.3.0 升到 1.8.0 的 AAR metadata 要求。任何消費這些
  模組的 host app，自身 `compileSdk` 須 `>= 35`，否則 Gradle 建置會在 AAR metadata 檢查
  階段失敗。不改動任何 public API，僅為建置環境前提變動，不計 semver BREAKING。

### Fixed

- **主播斷線後修復三個真機發現的播放 bug**（core）：RN bridge 缺 `@ReactModule` annotation
  導致必然 crash、media3 依賴版本衝突讓已修過的黑屏 bug 復發、IVS render surface 量不到
  非零尺寸永遠黑屏。三者皆真機端到端驗證修復有效。
- **EndScreen 直播結束畫面 gate 鎖存 `isLive`/`isFinishedLiveReplay`**（reference-ui），
  避免背景 channel-refresh job 誤判關閉 player。
- **延遲冒泡 sheet 關閉事件對齊滑出動畫**（reference-ui，Android-only），修復合流聊天疊在
  未收完的 sheet 上。
- **字幕疊層/釘選卡/公告底部安全間隙改為單一事實來源**（reference-ui）——同 iOS。
- **CC「未提供字幕」tooltip 邊界夾制後箭頭改為反向補償**（reference-ui）——同 iOS。
- **CC 不可用 tooltip 加螢幕邊界夾制**（reference-ui），避免直播回放時 tooltip 溢出螢幕
  右緣——同 iOS。
- **`PollManager` 首輪 poll 改立即發送**（core，Android-only），修復進直播間訊息延遲，
  追平 iOS 既有行為。
- **靜音圖示 attach 種子改讀新的 `MutePreferenceStore.current()`**（template）——同 iOS
  的 `isMuted` getter 修法，但改讀 store 本身（迴避 Android 專屬時序陷阱：attach 種子經
  `onInstantiate` hook 在 `LivebuyPlayerView` 自己的 `init {}` 內同步觸發，早於
  `userMuted` property 自己的 initializer 執行）；修復真機實測回報「音量圖示沒套用到」。
- **回放聊天室隱藏公式補上 `subtitleAvailable` 防禦性判斷**（reference-ui），與 iOS/Flutter
  結構一致——查證後確認 Android 現行 `SubtitleTrack` 架構下換片會主動清空 `enabled`，
  「CC 已開啟但字幕不可用」這個組合本不可能發生，本項屬防禦性 hardening，**非修復 Android
  上可重現的 bug**（詳見 `docs/reference-ui/parity-debt-ledger.md` #28）。

> 註：`rb-android-recommendation-switch-scroll-reset`（v4.17.0 已發佈功能）遺漏的兩張
> Roborazzi baseline PNG 已於本輪補齊。純測試完整性補件，無生產程式碼變動，不計入上方
> Fixed。

## [4.17.0] - 2026-09-10

> **Minor.** 同 iOS，自 `4.16.0` 以來累積 69 個 commit（Android 11 個獨立行為，另 2 個支援性
> baseline 重生 commit、1 個純 regression test（無生產程式碼變動）、1 個 Example demo app
> 修復不計入本檔）。**本輪唯一 BREAKING 僅影響 iOS，Android 不受影響**——本端無任何 API
> 簽章或預設行為變更。版號對齊 iOS SDK `v4.17.0`（兩端 lockstep）。內部 `versionName`
> （`X-SDK-Version`）不變。iOS 對照見
> [`livebuy-ios-sdk/CHANGELOG.md`](../livebuy-ios-sdk/CHANGELOG.md#4170---2026-09-10)。完整
> 敘述見 [`docs/release-notes/v4.17.0.md`](../docs/release-notes/v4.17.0.md)。

### Added

- **聊天室加入活動列改顯示訊息自帶主播名**（template + reference-ui）——同 iOS。
- **CC 字幕 icon 啟用時改 active 填色態**（reference-ui）——同 iOS。
- **直播模式點商品縮圖跳過關閉商品列表抽屜**（reference-ui）——同 iOS。
- **商品照片載入體驗優化**（reference-ui）——同 iOS。

### Changed

- **聊天室「最新訊息」pill 改白底 accent 字，並改水平置中**（reference-ui）：色源角色互換同
  iOS；本輪額外把對齊由貼右下角改為水平置中貼底，追平 iOS 既有版位。
- **EndScreen 直播結束畫面重新設計**——同 iOS（design R41）。
- **直播公告橫幅圖示改為自訂 bullhorn 向量路徑**——同 iOS。

### Fixed

- **換片時補齊 `variantPicker` 重置**（template）：五個商品明細 sheet-stack view-model 中，
  只有 `variantPicker` 換片時未被清空（其餘四個 Android 既有已涵蓋），本輪補上並追平
  iOS/RN/Flutter。
- **商品明細切換「更多商品」推薦商品時，捲動位置重置回最上方**——同 iOS。
- **已結束直播回放改用嚴格 `isLive` 排除，讓真正 VTT/CC 字幕可顯示**——同 iOS。
- **觀眾留言及非主播角色列暱稱冒號改回白色，不再誤套暱稱粉色**——同 iOS。

> 註：新增一支 Robolectric 回歸測試驗證 `PollManager` 對「換片時飛行中的過期 poll 回應」
> 本來就有結構性防護（與 iOS 這輪才修的 race 不同結論）。純測試新增，無生產程式碼變動，不
> 計入上方 Fixed。

## [4.16.0] - 2026-09-09

> **Minor.** 同 iOS，自 `4.15.0` 以來累積 109 個 commit（Android 17 個獨立行為）。**含 1 項
> ⚠️ BREAKING**（reference-ui-internal 視覺行為，本端 change 文件已自標，iOS 為文件一致性
> 同列）。版號對齊 iOS SDK `v4.16.0`（兩端 lockstep）。內部 `versionName`（`X-SDK-Version`）
> 不變。iOS 對照見
> [`livebuy-ios-sdk/CHANGELOG.md`](../livebuy-ios-sdk/CHANGELOG.md#4160---2026-09-09)。完整
> 敘述見 [`docs/release-notes/v4.16.0.md`](../docs/release-notes/v4.16.0.md)。

### Added

- **`LBChannel.isFlashSale`**（core，additive）——同 iOS。
- **`DefaultPlayerHeaderState.isFlashSale`**（template）——同 iOS。
- **商品名稱標籤系統落地**（design R39）——同 iOS，含「搶購中」LIVE 分支真實資料接線。
- **浮動小卡新增 `inset` host 覆寫參數**——同 iOS。
- **`CollapsibleLivebuyPlayer.theme` 改選填**，省略時比照內部 `LivebuyPlayer` 自解析
  （parity iOS/Flutter 既有行為）。
- **商品 sheet 開啟時抑制垂直滑動換片**——同 iOS。

### Changed

- **一般觀眾留言暱稱改粉色 `#FBB0B7` + 訊息不限行數**——同 iOS。
- **「介紹中」等化器圖示改呼吸動畫**——同 iOS（design R40）。
- **讚按鈕特效重寫**（design R37）——同 iOS。
- **⚠️ BREAKING — 讚特效 4 種圖案全改用真實 PNG 素材**：愛心圖案不再吃呼叫端 `color`/
  `theme.accent` 染色，改為顯示 PNG 本身烘焙好的固定色，推翻上一輪「愛心特殊、吃 accent」的
  決定（純視覺行為，無 API 簽章影響）。

### Fixed

- **商品明細大圖橫向換頁手勢改軸向優勢仲裁**，修復阻擋外層 sheet 垂直捲動。
- **直播公告橫幅換行行距補 explicit `lineHeight` 收緊**。
- **VOD「正在介紹」商品卡輪播出現時機提早於側欄/浮動商品袋**——同 iOS，改為共用同一渲染
  閘門（`shouldShowNowIntroducingCarousel`）。
- **`bindSession`/`clearUser` 對重疊呼叫改為序列化執行**（core）——同 iOS。

## [4.15.0] - 2026-09-07

> **Minor.** 同 iOS，自 `4.14.0` 以來累積 67 個 commit（Android 9 個）。**含 1 項 ⚠️
> BREAKING**（reference-ui-internal 視覺行為，同 iOS）。版號對齊 iOS SDK `v4.15.0`（兩端
> lockstep）。內部 `versionName`（`X-SDK-Version`）不變。iOS 對照見
> [`livebuy-ios-sdk/CHANGELOG.md`](../livebuy-ios-sdk/CHANGELOG.md#4150---2026-09-07)。完整
> 敘述見 [`docs/release-notes/v4.15.0.md`](../docs/release-notes/v4.15.0.md)。

### Added

- **`VIDEO_OPEN` 事件新增 `prev_video_id` / `next_video_id`**（core）——同 iOS。

### Changed

- **⚠️ BREAKING — 售完商品不再排除「介紹中」效果**：同 iOS 行為（本端 change 自身文件未標記
  BREAKING，但視覺結果與 iOS 完全一致，為文件一致性本輪一併列入）。

### Fixed

- **`PiPHelper.enterPiP` 崩潰防護**（core）：修復 host-fed 連結開啟（如「聯絡商家」）與
  auto-PiP 非同步觸發 race 導致的未捕捉 `IllegalStateException` 崩潰，改記錄
  `auto_pip_fallback` 指標並回傳 `false`。
- **LIVE 釘選卡售完商品顯示「已售完」**。
- **直播回放從未介紹過的商品縮圖點擊改為完全 no-op**。
- **直播回放從未介紹過的商品不顯示看講解/介紹中 UI**。
- **商品列表縮圖覆蓋層模式改讀 `isFinishedLiveReplay`**。
- **VOD 商品列表縮圖撤回「已結束」第三態**，同 iOS。
- **VOD 商品列表 sheet 置頂邏輯排除純 VOD**，同 iOS。

## [4.14.0] - 2026-09-07

> **Minor.** 本輪規模遠大於任何一輪先例（221 個 commit，v4.13.0 只有 25 個），主軸是「四端
> 100% 像素 parity」政策的補課批次。**含 3 項 ⚠️ BREAKING**（1 項 core 行為面 + 2 項
> reference-ui-internal）——比照 v4.5.0/v4.8.0/v4.9.0/v4.11.0/v4.13.0 先例，含 BREAKING 但
> 整輪仍判定 minor。**本輪對 core/template 層有實質觸碰**（與 v4.13.0「零 core」不同）。版號
> 對齊 iOS SDK `v4.14.0`（兩端 lockstep）。內部 `versionName`（`X-SDK-Version`）不變。iOS 對照
> 見 [`livebuy-ios-sdk/CHANGELOG.md`](../livebuy-ios-sdk/CHANGELOG.md#4140---2026-09-07)。
> 完整敘述見 [`docs/release-notes/v4.14.0.md`](../docs/release-notes/v4.14.0.md)。

### Added

- **直播回放版型統一**（`isFinishedLiveReplay`）——同 iOS。
- **四輪 design 改版**：R30/R32/R33/R34/R35/R36——同 iOS 對應項目。
- **直播入口卡新增關閉播放器後 2 秒緩衝**。
- **`enableDirectCloseButton` 全域預設設定**（新增可選參數本身為 Added；預設值翻轉見下方
  Changed）。
- **VOD 商品列表 sheet 回放/VOD 時介紹中商品也置頂到最前**（template 層）。

### Changed

- **⚠️ BREAKING — `enableDirectCloseButton` 全域預設值 `false → true`**：同 iOS，行為面
  BREAKING、非源碼面。
- **⚠️ BREAKING — VOD/回放輪播卡「▶ 時長」徽章移除**：design R33 明確拍板。同輪商品卡改白卡
  配色。
- **⚠️ BREAKING — MiniCart「介紹中」tag 機制移除**：`MiniCartPeek.kt` 移除
  `tag: String? = null` Composable 參數（`EqualizerGlyph` + accent 文字渲染區塊一併移除），
  對齊設計稿。
- **VOD 側欄浮動購物袋 icon 比例校正回 ~70%**。
- **collapsible 縮小懸浮播放器修復**：close 不再搶先重置 `isMinimized` 導致關閉後又跳全螢幕；
  in-place 換片同步 `onVideoChanged`。
- **icon 向量化**：CC icon 對齊設計稿、更多 sheet 分享 icon 改實心版。

### Fixed

- **開場影片播放期間 template 層抑制商品卡顯示**。
- **抽獎活動彈窗 CTA 移除已參加鎖定改可重複點擊**。
- **放大鏡 `overridePhotoURL` 空字串語意對齊 iOS/RN/Flutter**。
- **加購失敗回滾 dedupe 窗口 parity**（`android-cart-dedupe-rollback-parity-core`）。
- **開場影片結束/手動略過時補發 moment snapshot 防禦性修正**（`android-intro-end-momentstate-
  publish-core`，parity iOS；程式碼實際由 commit `759e8360` 帶走，內容經核實無損，詳見
  `v4-14-0-release-readiness/design.md` Decision 4）。
- **已結束活動與 winentry 隨每輪 `POLL_RECEIVED` 正確消失**。
- **聊天室主播名牌冒號間距修正**。
- **「更多」sheet 被聊天室擋住修正**。
- **公告橫幅配色/避讓區多輪修正**。

## [4.13.1] - 2026-09-03

> **Patch.** 同上 iOS 對應段落（見
> [`livebuy-ios-sdk/CHANGELOG.md`](../livebuy-ios-sdk/CHANGELOG.md#4131---2026-09-03)）——補齊
> v4.13.0（R29）design.md 當時刻意記錄的 Non-Goals 延後項：乾淨模式退出鈕像素對齊設計稿。
> **純 reference-ui 視覺修正，零 core / 零 livebuy-ui（template）層觸碰**。**iOS + Android
> 兩端 lockstep**。

### Fixed

- 乾淨模式退出鈕位置改依 LIVE / VOD-回放分流對齊設計稿：`start` 由 `12dp` 修正為 `14dp`，
  `bottom` 由固定 `72dp` 改為 `16dp`（LIVE）／`52dp`（VOD/回放）。icon（`DetailGlyph`）本已
  對齊設計稿，本次未改動。

## [4.13.0] - 2026-09-02

> **Minor.** 延續 v4.12.0，本輪 Android 主打**播放器手勢三度改版（R29）**：短擊切換「乾淨
> 模式」、雙擊送愛心整段退役（改為 VOD/回放雙擊 seek ±10 秒）、長按 VOD/回放近似 2 倍速快轉、
> 中央暫停覆蓋層移除、商品袋按鈕縮小、頂列新增靜音鈕。含 **1 項 ⚠️ BREAKING**（reference-ui
> 內部行為契約——手勢觸發語意整個對調，取代 R23 舊模型）——比照 v4.5.0/v4.8.0/v4.9.0/v4.11.0
> 先例，含 BREAKING 但整輪仍判定 minor。**本輪零 core / 零 livebuy-ui（template）層觸碰，對
> Tier 0 host 讀者零行為變化**。版號對齊 iOS SDK `v4.13.0`（兩端 lockstep）。內部
> `versionName`（`X-SDK-Version`，`1.3.0`）不變。iOS 對照見
> [`livebuy-ios-sdk/CHANGELOG.md`](../livebuy-ios-sdk/CHANGELOG.md#4130---2026-09-02)。

### Added

- **播放器手勢三度改版（R29）新增**：`cleanMode` 期間 `PlayerHeaderBar` 新增靜音切換鈕；新增
  「退出乾淨模式」小圓鈕。
- **已結束直播回放雙擊送愛心改延遲 commit 播放/暫停切換**（R29 之前的迭代，同輪一併收工）。
- **縮小按鈕 icon 放大 18dp → 20dp**，對齊設計稿。

### Changed

- **⚠️ BREAKING — 播放器手勢觸發語意整個對調**：取代 R23 定的「長按=乾淨模式、單擊=靜音/
  播放暫停」：短擊（不分直播進行中/預告/VOD/回放）切換 `cleanMode`；雙擊（僅 VOD/回放）依左右
  半螢幕 seek ±10 秒；長按（僅 VOD/回放）近似 2 倍速快轉。直播進行中/預告倒數不支援雙擊/長按。
- **移除**：中央暫停覆蓋層不再被組合；VOD/回放播放/暫停改由播放進度條展開態上的小按鈕操作。
- **商品袋按鈕縮小**，對齊設計稿。

### Fixed

- **切換影片/緩衝中中央暫停覆蓋層誤顯示修復**（R29 之前的迭代）。
- **縮小後輪播點回同一支影片無反應修復**——`CollapsibleLivebuyPlayer` open-signal 重開判定
  缺口（同批附帶 `android/sample/` demo host wiring 更新）。
- **現正直播提示鈕漏排除直播進行中場景修復**＋觸控範圍擴大至 48dp＋對齊設計稿縮小尺寸。

## [4.12.0] - 2026-09-02

> **Minor.** 延續 v4.11.0，本輪 Android 新增：現正直播「前往直播」提示鈕（VOD/回放偵測到同頻道
> 現正直播時顯示）、VOD 正在介紹中商品訊號（core）、活動入口 modal 曝露完整進行中活動清單+分頁
> 狀態＋分頁點/滑動切換（template＋reference-ui 兩層皆補齊，Android 本輪走完整條線），另加 4 項
> 視覺/缺陷修復。**無 BREAKING**（`grep -rli -i BREAKING` 掃過本輪所有相關 archived 目錄命中 22
> 個檔案，逐一核實皆為否定敘述或對 v4.11.0 既有 BREAKING 項的引用，無真實命中）。版號對齊 iOS SDK
> `v4.12.0`（兩端 lockstep）。內部 `versionName`（`X-SDK-Version`，`1.3.0`）不變。iOS 對照見
> [`livebuy-ios-sdk/CHANGELOG.md`](../livebuy-ios-sdk/CHANGELOG.md#4120---2026-09-02)。

### Added

- **現正直播「前往直播」提示鈕** — 觀看 VOD / 已結束直播回放時，若偵測到同一頻道現正直播中，顯示
  提示鈕引導前往直播。
- **VOD 正在介紹中商品訊號（core）** — `LivebuyPlayerView` 新增 VOD 播放進度對應的「正在介紹中
  商品」訊號，parity 既有 LIVE 行為。
- **活動入口 modal 多活動分頁點＋滑動切換（template＋reference-ui）** — `DefaultPlayerTemplate`
  反轉舊版「只取第一筆活動」決策，曝露完整清單與分頁索引；`ActivitySheet` 補上分頁點與滑動切換
  UI，`currentActivity` 語意等價替換（既有純讀取呼叫端可編譯通過，無 breaking）。**Android 本輪
  template＋reference-ui 兩層皆走完整條線**（不同於 iOS 本輪僅完成 template 層，reference-ui
  分頁視覺待後續）。
- **活動入口切換影片立即隱藏＋換片還原快取（template 層）** — 換片時活動入口立即隱藏，換回原片時
  從快取還原顯示狀態。

### Fixed

- **直播雙擊送愛心改延遲 commit 靜音＋可取消**，不再誤觸靜音閃爍。
- **OBS 斷播時直播中暫停鍵不再誤顯示**，回放/VOD 不受影響。
- **活動入口 modal 加入成功後自動關閉**，被閘攔截時維持開啟。
- **領獎 modal 頂部禮物徽章換成白底圓＋`WinTrophyGlyph` 對齊設計稿**。

### 排除範圍（本輪盤點確認，非缺漏）

- **`android/sample` 換片後輪播回原影片沒反應的修復**（commit `1851921d`）**不進本 CHANGELOG**——
  該修復僅觸碰 demo host app（`android/sample/`），不影響 `:livebuy` / `:livebuy-ui` /
  `:livebuy-reference-ui` 三個發佈模組，本輪 AAR 產物不含此檔案。

## [4.11.0] - 2026-09-01

> **Minor.** 延續 v4.10.0，本輪 Android 新增多項能力：播放器手勢重寫（乾淨模式）、直播抽獎活動
> 入口、VOD/回放播放進度條（Android **首次**）、雙擊送愛心（LIVE + 回放）、字幕 CC 開箱顯示、
> 中獎領獎分頁，另加 3 項 Android-only 視覺/缺陷修復。含 **1 項 ⚠️ BREAKING**
> （`WinClaimStage.CONFIRM_CLOSE` 移除，reference-ui-internal 範圍）——比照 v4.5.0/v4.8.0/
> v4.9.0 先例，含 BREAKING 但整輪仍判定 minor。版號對齊 iOS SDK `v4.11.0`（兩端 lockstep）。
> 內部 `versionName`（`X-SDK-Version`，`1.3.0`）不變。iOS 對照見
> [`livebuy-ios-sdk/CHANGELOG.md`](../livebuy-ios-sdk/CHANGELOG.md#4110---2026-09-01)。

### Added

- **播放器手勢重寫：乾淨模式** — 單擊行為依直播/VOD 分流；長按改為切換「乾淨模式」（隱藏頂欄/
  底部 bar/聊天等疊層），取代舊版「按住暫停」手勢。
- **直播抽獎活動入口按鈕與彈窗** — 綁定既有 `currentActivity` 綁定狀態，首次補上 UI 呈現。
- **VOD / 直播回放播放進度條（Android 首次）** — 補滿 core 1Hz 進度 pump + 控制轉發，reference-ui
  綁上播放進度條；拖曳時聊天室往上推、不是整段隱藏。
- **LIVE 進行中雙擊送愛心，擴大到已結束直播回放** — 兩個獨立 change：LIVE 進行中首次落地，同批
  次擴大到回放（parity 既有 LIVE 行為）。
- **字幕 CC 開箱即顯示 VTT 內容** — 同批修復側欄 CC 死按鈕（先前完全不會渲染，rail enablement
  餵值鏈斷裂）。
- **中獎領獎 modal 新增分頁** — 多筆中獎紀錄可翻頁瀏覽；同批活動/中獎入口堆疊順序反轉（活動入口
  改佔主槽，中獎入口讓位）。

### Changed

- **⚠️ BREAKING — 中獎領獎 modal 關閉機制簡化**：`WinClaimStage.CONFIRM_CLOSE` /
  `WinClaimPhase.CONFIRM_CLOSE` 移除，連同 ✕ 關閉鈕與「關閉視窗」二次確認文字鈕；modal 現在
  **只能透過 scrim（背景遮罩點擊）關閉**。**受影響對象**：直接窮舉 `WinClaimStage` enum 的
  host；走 turnkey 容器或不窮舉內部狀態列舉的 host 不受影響。（本輪訂正：原 archived proposal
  未使用「BREAKING」字樣標註此移除，實際行為與 iOS 一致，本輪 CHANGELOG 統一標註。）
- **中獎入口按鈕改款**：圓形 → 方形，拿掉脈動動畫與數字徽章。

### Fixed

- **LIVE 底部 bar 內容距底 16dp**：拿掉多餘外層 margin，內容真正貼齊底部。
- **頂欄與 LIVE 底部 bar 拿掉裝飾性漸層**。
- **播放進度條細線真正貼底**。
- **拖曳進度條中聊天室要往上推、不是整段隱藏修復**（`git show b2cd10df` 可核對——因與並行手勢
  重寫改動糾纏，經協調合併帶走，沒有獨立 openspec change 文件可引用，特此誠實記錄）。
- **愛心 icon 視覺填滿度對齊 iOS SF Symbol 觀感**。
- **LIVE 介紹中商品卡分頁點改靠右對齊**。
- **直播多商品同時介紹漏標 badge 修復**。
- **拖曳進度條中失焦（含觸發系統 PiP）後讀數卡住修復**：失焦視同放開手指，回前景後讀數不再
  卡住。

## [4.10.0] - 2026-08-28

> **Minor.** 延續 v4.9.1，本輪 3 項 Android reference-ui 視覺修復（純套件內部修正）+ 2 項本 repo
> 內建 `android/sample`+`android/shophost` demo app 的 host-wiring 修復（**不是**套件本身的行為
> 改變，見下方標註）。整輪判定 minor 的理由來自本輪 RN/Flutter 套件新增的 `titleScroll` 公開
> 能力（不隨本次 iOS/Android tag 對外發佈，見 release notes 說明）。版號對齊 iOS SDK
> `v4.10.0`（兩端 lockstep）。內部 `versionName`（`X-SDK-Version`，`1.3.0`）不變。iOS 對照見
> [`livebuy-ios-sdk/CHANGELOG.md`](../livebuy-ios-sdk/CHANGELOG.md#4100---2026-08-28)。

### Fixed

- **商品標題行距**：「更多商品」推薦格商品卡標題 `Text`（`.ROW`/`.GRID` 兩態）補上顯式
  `lineHeight`（對齊設計稿 `sdk-components.jsx` 的 `lineHeight: 1.3` 比例），修正先前依賴字型
  內建行高造成的視覺行距偏鬆。
- **直播愛心飄動動畫錨點對齊**：錨點 padding 由 `end=18dp,bottom=64dp` 修正為
  `end=28dp,bottom=70dp`，對齊設計稿 `LBPHeartBurst` 座標。
- **飄心動畫去 emoji 化**：飄動中的心先前用 Unicode 文字符號 `"♥"` 繪製（部分裝置會被系統以
  emoji 樣式呈現、忽略染色參數），改用既有向量 `HeartFillGlyph`，與 app 其餘心形 icon 一致。
- **不顯示庫存設定失效（`android/sample`+`android/shophost` demo app only）**：三個建構
  `LivebuyPlayerConfig` 的 host 端點先前沒有讀取
  `LivebuySDK.sdkConfig.extensions["show_stock"]` 並轉送，導致後台「不顯示庫存」設定在這兩個
  demo app 上被無視。已補上接線。⚠️ 這不是套件行為改變——`LivebuyPlayerConfig.showStock` /
  `LBShowStock.normalized()` 契約本身一直是對的；如果你自己的 host app 有同樣的接線缺口，會踩
  到一模一樣的靜默失效。
- **標題不跑馬燈設定失效（`android/sample`+`android/shophost` demo app only）**：同上三個建構
  點沒有讀取 `LivebuySDK.sdkConfig.extensions["video_title_scroll"]` 並轉送進
  `LivebuyPlayerConfig.titleScroll`，導致商家「標題不捲動」設定在這兩個 demo app 上永遠無效。
  已補上接線。⚠️ 同樣不是套件行為改變。

## [4.9.1] - 2026-08-27

> **Patch.** 延續 v4.9.0，本輪為純 bug fix（1 項 Android-only 視覺修復），無新增公開欄位、
> 無行為預設值改變、無 API 簽章變更。版號對齊 iOS SDK `v4.9.1`（兩端 lockstep）。內部
> `versionName`（`X-SDK-Version`，`1.3.0`）不變。iOS 對照見
> [`livebuy-ios-sdk/CHANGELOG.md`](../livebuy-ios-sdk/CHANGELOG.md#491---2026-08-27)。

### Fixed

- **聊天氣泡文字緊縮下沉到 composable 自身**：`ChatLine` / `EventJoinLine` / `ActivityLine`
  各自在自身內套用等效於 `ProvideTightText` 的緊縮文字度量（`includeFontPadding=false` +
  `LineHeightStyle`），不再依賴呼叫端外層 wrap；解決 QA harness / `@Preview` / 既有 Roborazzi
  測試直接掛載時視覺比 iOS 厚的問題。`Modifier.padding` 數值本身不變。

## [4.9.0] - 2026-08-27

> **Minor.** 延續 v4.8.0，本輪新增訂閱/收藏顯示開關（新公開設定欄位）＋底部 sheet 拖曳一系列
> 穩定化修復（上限收斂 90%→80%、多個手勢邊界 bug）＋一批視覺對齊設計稿與 Android-only parity
> 追平。有 1 項 BREAKING（host-facing 預設行為改變，見下方 Changed）。版號對齊 iOS SDK
> `v4.9.0`（兩端 lockstep）。內部 `versionName`（`X-SDK-Version`，`1.3.0`）不變。iOS 對照見
> [`livebuy-ios-sdk/CHANGELOG.md`](../livebuy-ios-sdk/CHANGELOG.md#490---2026-08-27)。

### Added

- **訂閱/收藏顯示開關**：Composable 層新增兩個 optional 參數，控制訂閱徽章/pill（同一旗標）與
  收藏鈕是否顯示，預設 **`false`**（隱藏）。
- **商品袋 icon 放大對齊 70% 比例**：主要商品袋按鈕與直播/回放底部 bar 商品袋 icon，兩個獨立
  渲染點皆已放大。純視覺，不影響互動行為。
- **一般觀眾留言加全形冒號分隔**：暱稱與訊息內容間新增冒號，對齊設計稿更新；9 張 Roborazzi
  baseline 重生。

### Changed

- **⚠️ 訂閱/收藏預設隱藏（BREAKING）**：既有 host 若未設定顯示開關，升級後訂閱徽章/pill、收藏鈕
  會從顯示變為隱藏。不影響任何 public API 簽章，既有呼叫碼零改動即可編譯運行；如需保留這些元素，
  顯式傳入 `true`。
- **底部 sheet 拖曳觸發區域觸控目標調整**：把手列高 16dp → 44dp → 32dp（兩輪迭代，內部視覺 pill
  尺寸不變，只調外層觸控熱區）。
- **底部 sheet 拖曳調高上限收斂 90% → 80%**：全部 5 個 sheet 共用同一個值，計算架構不變。
- **懸浮 widget 移除影片標題**：對齊設計稿無標題元素的版面。
- **Sale 徽章內部上下間距收緊**：對齊設計稿。

### Fixed

- **底部 sheet 拖曳三項邊界修復（真機驗證）**：Scrim 搶走把手拖曳觸控、卡片跟手位移不準確、
  調高後無法再調低，三項一併修正。
- **底部 sheet 調高後關不掉**：dismiss 門檻改為相對「調高過程曾到達過的峰值高度」計算，每個新
  手勢重新起算 floor（獨立模擬驗證 500dp→100dp 情境）。
- **商品明細巢狀推薦格恆顯示**：追平 iOS/RN/Flutter 既有行為（先前 Android 這條路徑會在特定
  情況下不顯示）。
- **點播間說明頁聯絡客服 icon**：換成新版 `ContactGlyph`，追平 iOS。
- **聊天室觀眾留言氣泡**：補回黑 0.42 透明度圓角氣泡底（先前遺失）；垂直 padding 5dp→3dp 對齊
  iOS。

## [4.8.0] - 2026-08-25

> **Minor.** 延續 v4.7.0 剛上線的「更多商品」推薦格，本輪多項精進＋新增商品選項可購性計算＋
> icon 對齊新版設計稿。有 2 項 package-internal BREAKING（非 public API 簽章變更，見下方
> Changed）：推薦格導覽簡化（移除巢狀 breadcrumb 返回）；iOS-only 拖曳手勢局部回退（不影響
> Android）。版號對齊 iOS SDK `v4.8.0`（兩端 lockstep）。內部 `versionName`
> （`X-SDK-Version`，`1.3.0`）不變。iOS 對照見
> [`livebuy-ios-sdk/CHANGELOG.md`](../livebuy-ios-sdk/CHANGELOG.md#480---2026-08-25)。

### Added

- **商品選項不可購性計算＋disabled 攔截**：多層規格選項（如顏色×尺寸）改用精確比對取代先前的
  子字串搜尋，不可購組合顯示 disabled 灰階並攔截點擊。
- **`LBProduct` 新增 `description` 欄位（`String?`）**：承載商品真實介紹文字，Gson 預設容錯
  （缺鍵/null → `null`）。
- **「更多商品」推薦格新增原價劃線顯示**：推薦卡片新增原價欄位透傳與劃線渲染，並修正呼叫端
  `hideSub` 判斷邏輯缺口（劃線資料已透傳但呼叫端先前沒有正確依「原價是否非空」決定是否顯示），
  修正後原價劃線功能才真正生效。
- **icon 對齊新版設計稿**：8 個 composable 改寫/新增對齊 `icons.jsx` 新版設計來源，30 張
  Roborazzi baseline 重生。純視覺，不影響互動行為。
- **商品袋 row 播放提示改為「看講解」白底膠囊**：對齊設計稿 R21，tap handler 邏輯不變。

### Changed

- **⚠️ 「更多商品」推薦格導覽簡化（BREAKING，reference-ui 內部行為，非 public API）**：移除
  v4.7.0 引入的 breadcrumb 逐層返回機制，header 關閉鈕永遠是「✕ 全部關閉」；播放圖示換片後
  額外呼叫既有的 `closeDetail()`，整個商品 sheet stack 隨換片一併關閉（v4.7.0 是「换片不連動
  dismiss」）。如果你的 host 依賴 v4.7.0「推薦格巢狀返回」行為，本版已改變。
- **「更多商品」推薦格上限 4 → 12**。
- **換片時一併關閉外層商品袋/清單抽屜**：先前換片後外層抽屜若已開啟會維持開著，本版起一併關閉。
- **商品介紹文字區改顯示真實資料**：v4.7.0 上線時固定顯示佔位文案，本版接上真實
  `LBProduct.description`；**沒有真實介紹文字時整個區塊（含標題）都不顯示**，不再顯示佔位文案
  （比照既有 `brief` 欄位「空字串不畫」規則對齊）。
- **更多商品卡片版面調整**：原價移到售價下方、加購鈕貼齊卡片底部；grid 卡片移除邊框。
- **商品明細 sheet 底部灰色間隔修正**：捲到底時原本會露出外層灰色背景的間隔，本版移入白卡內側，
  捲到底不再露灰。
- **iOS-only 拖曳手勢局部回退**（不影響 Android）：iOS 端把 v4.7.0 整併的拖曳調高/收合單一
  連續手勢局部撤回為各自獨立判斷；Android 維持 v4.7.0 的整併手勢不變。

### Fixed

- **推薦資料源改從容器持久快取退回提供**：修正特定邊界情況（容器快取命中但欄位為空）下漏抓
  推薦資料的問題；純技術韌性修正，行為對使用者不可見。

## [4.7.0] - 2026-08-25

> **Minor.** 新增 3 項 host-facing 能力——商品明細/加購 sheet 的 Sale 促銷徽章、`LBProduct` 補上
> `videoId` 欄位、商品明細新增「商品介紹」區塊＋「更多商品」2×2 推薦格；另把底部 sheet 的拖曳
> 調高與拖曳收合手勢整併為單一連續手勢並擴大到全部 5 個 sheet。版號對齊 iOS SDK `v4.7.0`（兩端
> lockstep）。內部 `versionName`（`X-SDK-Version`，`1.3.0`）不變。iOS 對照見
> [`livebuy-ios-sdk/CHANGELOG.md`](../livebuy-ios-sdk/CHANGELOG.md#470---2026-08-25)。

### Added

- **商品明細 / 加購 sheet 新增 Sale 促銷徽章**：商品有原價（劃線價）且未售完時，商品圖 / 96×96
  縮圖旁顯示一個「Sale」徽章 chip（accent 底色、白字，`SaleBadge` composable）；純 reference-ui
  視覺渲染，不需任何新的資料欄位或 view-model 改動，售完或無原價時不顯示。
- **`LBProduct` 新增 `videoId` 欄位（`String?`）**：承載 `LBChannel.otherGoods[]` 每筆商品所屬的
  影片 id（一般 `goods[]` 內項目此欄位為 `null`），Gson 預設容錯（缺鍵/null → `null`）。補齊
  `component-contracts` 規格先前已要求、但四端從未真正實作的缺口，是下方「更多商品」推薦格能夠
  換片的必要資料來源。
- **商品明細新增「商品介紹」文字區 ＋「更多商品」2×2 推薦格**：`DETAIL` 呈現底部新增商品介紹
  說明文字（後端 `description` 欄位就緒前，先以固定文案佔位）與最多 4 筆「更多商品」推薦卡片
  （資料源 `LBChannel.otherGoods`，過濾掉目前商品）。點推薦卡的播放圖示會直接換到該商品所屬
  影片（沿用既有容器層換片機制，比照 EndScreen 熱門推薦的既有模式，不新增換片入口）；點卡片
  本體或加購鈕會切換到該商品自己的明細/加購畫面——同一個 sheet 換內容＋本地返回路徑（Compose
  `Box` 疊層比照既有 zoom overlay 寫法，非疊出第二個 sheet 實例），header 關閉鈕在有返回路徑時
  變成「返回」；從推薦卡加購會帶該商品自己的 `videoId`，確保購物車去重鍵 `(goodsId, videoId)`
  正確。商品卡新增 `hideSub`/`onPlayClick` 兩個渲染參數，grid 呈現的播放鈕改為右上角呼吸動畫
  圓鈕＋獨立加購圓鈕，既有 row 呈現的播放提示改為「看講解」文字膠囊（既有 `RowCartButton` 不
  動）。
- **Roborazzi baseline 新增/重錄**：Sale 徽章新增後，既有帶原價未售完的 in-stock snapshot（含
  `ProductDetailSheetSnapshotTest` / `AddToCartSheetSnapshotTest`）已重新錄製；新增反例（無原價 /
  售完不顯示）baseline。

### Changed

- **底部 sheet 拖曳調高與拖曳收合整併為單一連續手勢，並擴大到全部 5 個 bottom sheet**：先前僅
  商品明細 / 加購 / 補貨通知三張 sheet 可選擇性拖曳調高（`resizable = true` opt-in，下限寫死
  25%），本版起商品列表抽屜（`ProductListSheet`）與影片資訊面板（`VideoInfoPanel`）也一併具備
  拖曳調高能力；往上拖調高、往下拖收合合併成同一條手勢——高度下限改為「該次呈現實際渲染出的
  高度」而非寫死值，超出下限才轉為既有的拖曳收合位移（沿用既有 100dp 累積位移門檻與彈回/滑出
  動畫，門檻本身不變）。**商品明細（`DETAIL`）呈現的預設高度上限由 v4.6.2 的 90% 改回 50%
  （內容自適應）**——90% 現在只在使用者主動拖曳到頂時才出現，不再是開啟就逼近全螢幕的預設值；
  如果你的 host 依賴 v4.6.2「明細一開啟就是 90%」的行為，這個預設值本版已改變。`ADD_TO_CART`
  與補貨通知既有固定 40% 高度不受影響。

## [4.6.2] - 2026-08-24

> **Patch.** 觀看人數進場假 0 修復 + 一批 reference-ui 視覺/互動細節收斂，無新增符號、無破壞性
> 變更。版號對齊 iOS SDK `v4.6.2`（兩端 lockstep）。內部 `versionName`（`X-SDK-Version`，
> `1.3.0`）不變。iOS 對照見
> [`livebuy-ios-sdk/CHANGELOG.md`](../livebuy-ios-sdk/CHANGELOG.md#462---2026-08-24)。
> 本版 2 項為 **iOS-only**（下方已標註），Android 無對應改動——四端一致的其餘項目皆兩端同步。

### Fixed

- **觀看人數進場顯示假 0**：`publishMomentState()` 組裝 `viewerCount` 時，`channel` 尚未 resolve
  （含 `unload()` 清空 channel）不再硬編覆寫成 `0`，改為沿用上一個已知值；`VideoInfoPanel` 觀看
  人數徽章新增第四道顯示閘——冷啟動、真實資料尚未到位期間不渲染任何具體數字（含 `0`）。兩者
  共同解決「一進入直播間先顯示 0、過一陣子才變成正常人數」的症狀。
- **公告分頁為空時不再顯示灰階死路徑**：`VideoInfoPanel` 的公告分頁在系統公告與商城公告皆空
  時，改為整個不渲染，不再畫出永遠點不動的 disabled 灰階分頁。
- **商品袋縮圖跳轉後自動收合**：商品清單抽屜內點擊商品縮圖跳轉到影片對應時間點時，同步關閉
  商品清單抽屜。
- **PlayerHeader 商家 pill 背景收斂**：移除整塊商家資訊（logo / 標題 / 商家名稱 / LIVE 標籤 /
  觀看人數）共用的半透明灰底，改由觀看人數獨立套用該背景，對齊最新設計稿。
- **Feed 訊息頭像/icon 先隱藏**：聊天 / 活動 feed 每則訊息前方的 24dp 圓形頭像/icon 槽暫時隱藏，
  文字/氣泡貼齊列最左側起點（可逆的暫時性設計決定，繪製邏輯保留）。
- **商品明細 sheet 拖曳調整高度 + 收藏鈕橫排內置 + 明細呈現拉高到 90%**：商品明細 / 加入購物車 /
  補貨通知三個底部 sheet 的把手新增拖曳即時調整高度（25%–90%）能力；收藏鈕從底部操作列移到
  內文區塊置中橫排；商品明細（`DETAIL`）呈現高度上限由 50% 提高到 90%。
- **直播疊層聊天室左邊距 / 釘選商品卡右邊距對齊底部 icon**：對齊底部功能列購物袋（左）與愛心
  （右）icon 的既有 10dp 邊距。
- **商品搜尋框移除清除鈕，只留取消**：商品清單 sheet 展開態搜尋框移除叉叉清除鈕，只留取消
  （收合整個搜尋列並清空查詢字串）。

### Changed

- **直播進行中停用垂直滑動切影片**：先前任何播放狀態下垂直滑動皆會切換影片，本版起直播正在
  進行中時滑動不再切換影片（拖曳仍會被手勢層吞掉，不會誤觸 tap-to-mute / hold-to-pause）；
  預告倒數（upcoming）與已結束直播的回放（finished-live replay）不受影響，維持可滑動切片。

### 不在本版（iOS-only，Android 無對應改動）

- 底部 sheet 拖曳關閉不再跳動。
- 聊天氣泡垂直間距收緊（iOS `LBChatLineRow` 一般觀眾留言分支）。

## [4.6.1] - 2026-08-13

> **Patch.** 補齊一個既有背景繪製語意的缺口，無新增符號、無破壞性變更。版號對齊 iOS SDK
> `v4.6.1`（兩端 lockstep），本輪共用功能為 feature-equivalent。內部 `versionName`
> （`X-SDK-Version`，`1.3.0`）不變。iOS 對照見
> [`livebuy-ios-sdk/CHANGELOG.md`](../livebuy-ios-sdk/CHANGELOG.md#461---2026-08-13)。

### Fixed

- **`ScrollableCarouselView`（`CarouselView.kt` 同檔內獨立 composable，`MinimalDesign.WidgetCarousel`
  使用的 turnkey 全量水平捲動變體，`LivebuyWidget` drop-in 容器實際渲染的表面）根 `Column` 補畫
  `widget_bgcolor` 衍生後的背景色**，比照既有「窗口式」`CarouselView`（`WidgetOverlayView`
  CAROUSEL 分支使用的表面）與 `VideoShopGridView` 語意：合法 hex 覆寫背景；缺值 / 空字串 /
  `null` 維持既有背景值不變，不引入新預設色。`widget_color`（文字色反轉）與背景色可同時獨立
  生效。這是 v4.6.0 讓「窗口式」`CarouselView` 補畫背景時明確排除、並寫進 spec 當作正式
  Requirement 排除條款的缺口（`ScrollableCarouselView` 維持不繪製背景的現狀）——本版推翻該
  排除，drop-in 容器實際渲染的輪播 widget 才真正會顯示商家設定的背景色。
  > 測試環境備註：Roborazzi 的 composable-only capture（無 host Activity）下，
  > `ScrollableCarouselView` 未設定背景時先前渲染為完全透明像素；補畫後即使未設定
  > `widget_bgcolor`，該區域也會變成不透明的既有背景色（色值不變，只有 alpha 從 0 變 255）——
  > 這只影響測試快照，不影響真實 App 內的實際顯示效果。2 個既有 Roborazzi baseline 因此重新
  > 錄製，非行為 regression；另有一個既有色彩反轉 golden（`widget-embed-inverted-scrollable-carousel.png`）
  > 因新背景繪製需要程式碼修正（顯式提供匹配的 `widgetBgcolor`），非單純重錄。

## [4.6.0] - 2026-08-12

> **Minor.** 兩項 reference-ui 新增設定面，皆 additive，無移除、無破壞性變更。版號對齊 iOS SDK
> `v4.6.0`（兩端 lockstep），本輪共用功能為 feature-equivalent。內部 `versionName`
> （`X-SDK-Version`，`1.3.0`）不變。iOS 對照見
> [`livebuy-ios-sdk/CHANGELOG.md`](../livebuy-ios-sdk/CHANGELOG.md#460---2026-08-12)。

### Added

- **`LivebuyPlayerConfig` 新增 `position: String?` 欄位**（DEFAULT `null` → 右下角，即既有
  落點）。`CollapsibleLivebuyPlayer` 縮小後出現的懸浮預覽卡先前恆固定右下角，現在依此欄位比照
  「現正直播」入口（`LivebuyLiveEntryConfig.position`）換邊——複用同一套
  `LBFloatingEntryPosition.normalized()` 正規化邏輯（`LivebuyLiveEntry.kt`），懸浮卡靜止對齊 /
  padding / 拖曳夾限三處共用同一次解析結果。未注入時渲染與現況逐位元組相同（既有
  Roborazzi baseline 零變動）。
- **`CarouselView`（輪播 widget）根 `Column` 補畫 `widget_bgcolor` 衍生後的背景色**，比照既有
  `VideoShopGridView` 語意：合法 hex 覆寫背景；缺值 / 空字串 / 不可解析維持既有背景值不變，不
  引入新預設色。`widget_color`（文字色反轉）與背景色可同時獨立生效。`ScrollableCarouselView`
  （獨立的 turnkey 捲動變體）維持不繪製背景的現狀，不在本項範圍內。
  > 測試環境備註：Roborazzi 的 composable-only capture（無 host Activity）下，`CarouselView`
  > 未設定背景時先前渲染為完全透明像素；補畫後即使未設定 `widget_bgcolor`，該區域也會變成
  > 不透明的既有背景色（色值不變，只有 alpha 從 0 變 255）——這只影響測試快照，不影響真實 App
  > 內的實際顯示效果（真實 App 的輪播容器本來就疊在有背景色的頁面之上）。4 個既有 Roborazzi
  > baseline 因此重新錄製，非行為 regression。

## [4.5.0] - 2026-08-12

> **Minor — 一條 BREAKING 移除，但實務衝擊視為零（見下方 `Removed` 說明）。** 版號對齊 iOS SDK
> `v4.5.0`（兩端 lockstep），本輪共用功能為 feature-equivalent。內部 `versionName`（`X-SDK-Version`，
> `1.3.0`）不變。iOS 對照見 [`livebuy-ios-sdk/CHANGELOG.md`](../livebuy-ios-sdk/CHANGELOG.md#450---2026-08-12)。

### Removed（⚠️ BREAKING）

- **⚠️ 移除 `LBWidgetResponseDTO` / `LBWidgetResponse` 的 `showGoods: Int?`**（含 data class 建構子
  參數）。該欄位對應的 wire key `show_goods` **後端從未 emit**，因此它永遠是 `null` —— 留著等於在
  public API 上擺一個看起來可用、實際永遠沒值的假設定。其原本標註的語意（「0=名後 / 1=影片中 /
  2=不顯示」）源自後端 repo 一則已被該 repo 自己更正的稽核錯誤。**遷移**：wire 上真正承載「商品卡
  顯示模式」的是新增的 `productCard`（見下方 `Added`）。讀過 `showGoods` 的 host 只可能拿到
  `null`，改讀 `productCard` 即可；若原本就寫了 null 分支，刪掉該欄位的引用即可編譯。
  **為什麼仍是 minor、不是 v5.0.0**：該欄位對應的 wire key 後端從未送過值，repo 內零消費端——沒有
  任何一個真實 host 讀過非 `null` 的值。實務衝擊視為零，這是團隊已確認的判斷，非自動套用 SemVer
  字面規則。

### Added

- **`LBWidgetResponse.productCard: String?`** —— `POST /sdk/widget` 回應 root 的 `product_card`
  raw passthrough。語意為 widget 輪播卡上「商品卡」的顯示模式，後端值域 `below`（卡片下方）/
  `inside`（卡內疊層）/ `hidden`（不顯示），後端預設 `inside`。**SDK 不解讀語意、不據此排版**。
  缺欄位或 JSON `null` → `null`，**SDK 刻意不補後端預設 `"inside"`**，讓 UI 層能區分「後端沒送」
  與「後端明確送 inside」。
- **`LivebuyWidgetCore.productCard: String?`** —— 同一個值的 host 可讀唯讀狀態（`private set`），
  比照既有 `widgetColor` / `widgetBgcolor`，於 carousel / grid 載入成功後更新。floating
  （`/sdk/widget/live`）不帶此欄，維持 `null`。
- **Widget 輪播卡依 `product_card` 渲染三態**（`CarouselCardView`）——`inside`（維持既有縮圖內
  dark-glass 疊層，像素不變）/ `below`（商品卡移到縮圖外，落在**標題之下、卡片最底**；未綁商品時
  渲染等高透明佔位維持同列同格等高）/ `hidden`（完全不畫，不留佔位）。缺值或白名單外字串一律
  fallback 為 `inside`。
- **Widget 表面顏色接上 `widget_color` / `widget_bgcolor`**——`CarouselView` / `ScrollableCarouselView` /
  `VideoShopGridView` 三個 widget 表面依後台設定衍生文字與背景色：`widget_color == 2` 時文字轉
  `#FFFFFF`（`1` 不覆寫）；`widget_bgcolor` 為合法 hex 時覆寫背景（空字串 / `null` / 缺 key 視同
  不覆寫）。未設定時渲染與現況不變。僅套用於這三個 widget 表面，不影響全域主題。
- **商品明細 / 快速購買 sheet 新增庫存文案開關** `LivebuyPlayerConfig.showStock`（DEFAULT
  `true`）——`false` 時「只剩庫存 N 組」整行不畫、不留佔位，既有「售完不顯示」閘不變（AND 關係）。
- **PlayerHeader 標題新增跑馬燈開關** `LivebuyPlayerConfig.titleScroll`（DEFAULT `true`）——是否
  捲動仍 100% 由內容是否覆蓋容器的量測決定，`titleScroll` 是疊加在量測之上的後端能力閘（AND
  關係），`false` 時維持既有單行省略顯示、行高不變（含直播預告 upcoming 分支）。
- **浮動直播入口新增初始落點與延遲出現時機**（`LivebuyLiveEntryConfig`）——`position`（`null` →
  右下，既有落點）/ `timing`（`null` → 立即，既有時機）/ `delaySeconds`（DEFAULT `3`）。`timing
  == "delay"` 時延遲指定秒數才出現並播進場動畫；`immediate` 維持現況、零行為變動。可拖曳與不可
  拖曳兩種模式皆適用。

### Fixed

- **`widget_color` 為不可解析字串或非數值型態時，不再讓整份影片清單消失。** 該欄宣告型別是 Int，
  但後端 widget-group override 路徑是逐字賦值、沒有整數轉型。Gson 的預設 `Integer` adapter 遇
  `"abc"` / `"2.7"` / `true` / `{}` 會在 `fromJson` 當下拋 `JsonSyntaxException`，早於
  `WidgetResponseMapper` 執行 → 例外冒到呼叫端，**整個 widget 影片清單消失**。現改掛 field-scope
  `LenientNullableIntDeserializer`：Int 與數字字串（`"2"`）皆正確解析，其餘一律落預設 `1` 且不
  拋錯。**API 面零變化**（`widgetColor` 仍是 `Int`）。
- **`sdkConfig.extensions` / `layout.player` / `layout.widget` 巢狀值正規化為純 Kotlin 型別**，
  不再洩漏 `org.json` 內部表示（`org.json.JSONObject` → `Map`、`org.json.JSONArray` → `List`、
  `JSONObject.NULL` → Kotlin `null`）。此前巢狀值（如後端新增的 `extensions.floating_app`）會
  原封不動帶著 `org.json` 內部型別流到下游——RN Android bridge 因型別不是 `Map` 而序列化成 JSON
  字串（同一份 JS 程式碼在 iOS/Android 行為不同）、`JSONObject.NULL` 不是 Kotlin `null` 導致既有
  `filterValues { it != null }` 濾不掉、Flutter `StandardMethodCodec` 不支援 `org.json` 型別而
  出錯。純量值（此前一直存在的情況）行為不變。**API 面零變化**（`extensions` 仍是
  `Map<String, Any?>`）。
- **浮動直播入口關閉鈕改對齊現行設計稿。** 舊造型抄自一個已於 2026-06-09 移除的設計元件（框外
  24dp 深色玻璃 + 白描邊），現改為框內右上 20dp、`rgba(0,0,0,0.55)`、無描邊（對齊現行
  `sdk-components.jsx:LBPFloatingWidget`）。卡片本身尺寸與位置不變，只有關閉鈕像素改變。
- **In-app browser（聯絡商家 / 中獎領獎頁尾法務連結）改開在呼叫端 task。** 先前 Custom Tabs 被
  無條件加上 `FLAG_ACTIVITY_NEW_TASK`（測試環境遺留的保底邏輯被固化進正式行為），使用者點擊後
  落在另一個 task——recents 出現兩張卡、返回鍵回不到播放器，體感等同跳出 App。現在能解析出
  host Activity 時不再加此 flag（同 task 開啟）；解析不到才維持加上（避免非 Activity context
  拋 `AndroidRuntimeException`）。

> **平台範圍**：iOS + Android 兩端本輪皆完整落地（parity change，見 iOS CHANGELOG）。
> React Native / Flutter 對應能力已在主線，隨各自待發 `2.0.0` 出貨。

---

## [4.4.0] - 2026-07-31

> **Minor — no source-breaking change, source-compatible (one behavior BREAKING, see `Changed`).**
> Version aligned to the iOS SDK `v4.4.0` (cross-platform lockstep) and feature-equivalent on the
> shared changes. Ships the URL-open policy + host routing (including two real Android security
> bypass fixes), guest-nickname verification hardening, and clickable win-claim modal footer links.
> The internal `versionName` (`X-SDK-Version`, `1.3.0`) is unchanged. 詳見
> [`docs/release/v4.4.0-tag-runbook.md`](../docs/release/v4.4.0-tag-runbook.md) 與
> [release notes](../docs/release-notes/v4.4.0.md)。

### Changed（⚠️ 行為變更 — 唯一「不改簽章但行為會變」的一條，請先讀）

- **⚠️ 商品導購頁連結（`diversion == 1`，host 未攔截時）改依網址分流**（`a15163a5`，parity iOS
  `5457c97e`；消費 core `d408b23a` 新增的 `LBURLOpenPolicy.decide(rawUrl:)`）。**規則**：
  `livebuy.tv`（含任意層子網域）→ 維持 in-app（Chrome Custom Tabs）；其他可開網址
  （`http`/`https`/`mailto`/`tel`/`sms`）→ 系統瀏覽器；不在允許清單內（`javascript:` /
  `intent:` / `data:` / `file:` / 自訂 scheme 等）→ 安全 no-op（先前無 scheme 過濾，可能被原樣
  丟進 `CustomTabsIntent`）。**典型後果**：非 `livebuy.tv` 網域的商品導購頁會從 Custom Tabs 改
  為 eject 到系統瀏覽器——這是刻意的行為變更，不是 regression。host 攔截順序逐字不變，策略只在
  host 未攔截時套用。**API 面零破壞**：`DefaultPlayerTemplate` 建構子本來就是 `internal`，host
  從未能注入 opener，相容性只涉及 `livebuy-ui` 模組內與其測試。Android 本輪只有商品導購頁這一個
  出口（客服連結呈現在 reference-ui 層，本輪未動）。

### Added（新公開面，皆 additive、源碼相容、無 breaking）

- **`tv.livebuy.sdk.core.LBURLOpenPolicy.decide(rawUrl: String)` / `LBURLOpenTarget` /
  `LBLegalLinks.TERMS_OF_USE` / `.PRIVACY_POLICY`**（`d408b23a`，parity iOS `dcea410f`）——純函式
  URL 開啟目標裁決規則與法務連結網址事實來源。對 host 而言是**可選用的新增 API**（不呼叫即無任何
  行為變化）；SDK 內部的消費點隨本版一起出貨，見上方 `Changed`（view-model 層 `a15163a5`）與下方
  `Fixed / drop-in behavior`（reference-ui 層 `fc278b0b`）。🔴 **一併
  修掉兩個真實繞過**：① `intent:` scheme 先前未過濾，`diversionUrl` 這類後端可控字串可被原樣送進
  `CustomTabsIntent`（公認可觸達任意 exported component 的向量），新策略的正面 scheme 允許清單在
  呈現之前就擋下它；② API ≤ 26（`minSdk` 是 24，實際出貨環境）`android.net.Uri` 以 authority 內
  **第一個** `@` 切 userinfo 的解析差異，會把 authority 中間片段誤判為 host（例如
  `https://a@develop.livebuy.tv:8443@attacker.example/x` 誤判 host 為 `develop.livebuy.tv`，
  真實連線目標其實是 `attacker.example`），修法為 in-app 授予加上第二個連言條件（解析器回報的
  host 須與 authority 依 WHATWG 推導的 host 一致）。host 不需要做任何事，兩者皆在 SDK 內部判定
  完成。
- **`LivebuyPlayerView.suspend fun setGuestNicknameVerified(name: String)`**（`6cc0f973`，parity
  iOS `81a76425`）——設定留言暱稱前先對目前 video 呼叫既有 `checkName` 驗證，通過才持久化 + 廣播
  `AUTH_STATE_CHANGED`；被取走或其他錯誤一律不持久化、不廣播，拋出可分辨的 `LBError`（複用既有
  `GuestNameTaken` / `NetworkError` 等分類，不新增 case）。既有 `LivebuySDK.setGuestNickname(name)`
  （同步、無驗證）簽章與行為不變。
- **`setGuestNicknameVerified` 不再有靜默成功路徑**（`4f5b4adf`，parity iOS `12c894a4`）——先前
  有三道 `return` 會在完全沒有提交暱稱的情況下正常返回（名稱 trim 後為空 / SDK 未 configure /
  播放器未載入影片）。現在一律 `throw`：SDK 未 configure → 複用既有 `LBError.NotConfigured`；
  名稱為空或無影片 → **新增** `LBError.NicknameSetPreconditionFailed`（`object`），
  `LivebuySDK.errorCode()` 補上 `"nickname_set_precondition_failed"` 映射（與 iOS 字串逐字一致）。
  public 簽章不變（本來就是 `suspend fun`），成功路徑與 `checkName` 失敗映射完全不變。⚠️
  `LBError` 是 `sealed class` 且既有 `when` 分支已有 `else`，新增此 `object` **不會**讓既有程式碼
  編譯失敗（與 iOS Swift exhaustive switch 不同）；若你的 `when` 對 `LBError` 做 exhaustive 處理
  且沒有 `else`，需留意新增這個 case。

### Fixed / drop-in behavior（reference-ui + turnkey，drop-in `LivebuyPlayer` 使用者自動生效）

- **中獎領獎 sheet 底部使用條款／隱私政策改為可點擊**（`fc278b0b`，parity iOS `55ef0e8d`）——先前
  是單一組合字串、純版面佔位；現在拆成兩段各自可點擊，經 `LBURLOpenPolicy.decide()` 裁決開啟方式
  （Chrome Custom Tabs / 系統瀏覽器 / 安全 no-op），連結來源為 `LBLegalLinks`。兩個開啟入口皆接進
  既有的外送啟動 PiP 抑制閘（見下方 `f608b9fb`）。8 張 Roborazzi baseline 因 footer 拆成獨立可點
  擊區塊產生的次像素捨入差異已重新產生並驗證 `changed:0`。
- **暱稱被佔用時就地顯示錯誤、不關閉 modal**（`bccfd0f8`，parity iOS `fad82c7f`）——暱稱設定 modal
  送出改走 `setGuestNicknameVerified`，只有驗證成功才關閉；被取走或其他錯誤則以 inline 錯誤留在
  modal 內讓使用者改名重試。`onSubmit` 簽章維持 `(String) -> Unit` 不變，既有呼叫端零改動。一併
  修掉一個併發世代缺失（送出→取消→改點加入活動會讓舊請求對新一次呈現送出 join、關掉正在輸入的
  modal，加 `presentationGeneration` gate 堵住）。
- **送出中 CTA 保留品牌填色，補上四端最後一格交集態**（`6836633b`，parity iOS/Flutter/RN 既有
  行為）——送出中若使用者中途清空輸入框，先前 Android 的 CTA 會因 `canSubmit` 轉假而退成灰色
  disabled 面。改為填色 / 標籤色吃 `submitting || canSubmit`，互動仍鎖在 `canSubmit &&
  !submitting`。
- **中獎領獎 sheet 的 scrim 全 stage 吃掉點擊**（`3f7aeb3d`）——`claim` / `submitting` / `fail`
  階段的 scrim 先前只在 `done` 階段才掛觸控攔截，其餘階段的點擊會穿透到底下播放器的靜音手勢層。
  現在任何 stage 皆無條件吸收觸控，是否觸發 dismiss 仍只在 `done` 階段生效。
- **分享 / 服務連結 / 外部直播卡不再誤觸發 PiP**（`f608b9fb`）——先前跳出分享 chooser、Custom
  Tabs、或外部直播卡時，容器會誤判為「使用者離開」而自動進入 PiP。新增外送啟動抑制閘：主動啟動
  外部 Activity 期間暫停三條 PiP 進入路徑，回前景後依「SDK 是否真的武裝過這個 Activity」的追蹤
  結果復原，涵蓋 host Activity 在復原前被系統銷毀的情境。

### Notes

- **未新增 / 移除 / 改名任何既有 host-facing public 符號**、無參數型別變更、無 wire 破壞。本版
  唯一需要 host 留意的是上方 `Changed` 小節的商品導購頁開啟方式（Android 本輪影響面小於 iOS——
  iOS 另有客服連結出口，Android 沒有）。
- **發佈通道**：Pages `maven-metadata.xml` 為**累加**語意——本版上線後**九版並存**
  （3.1.3 / 3.2.0 / 3.2.1 / 3.2.2 / 4.0.0 / 4.1.0 / 4.2.0 / 4.3.0 / 4.4.0），舊版仍可解析。
- **RN / Flutter 本輪不發**（停在待發 `2.0.0`）；本版全部主題於其主線皆已落地，隨各自 2.0.0 出貨。

## [4.3.0] - 2026-07-28

> **Minor — no source-breaking change, source-compatible.** Version aligned to the iOS SDK `v4.3.0`
> (cross-platform lockstep) and feature-equivalent on the shared changes. Ships the win-claim email
> flow (`AWARD_CLAIM_RESULT` 4 → 10 keys + a four-stage turnkey claim sheet), product-award
> auto-add-to-cart (`CART_ADD_REQUEST` gains an optional `award_winner_id`), the three-gate join-event
> CTA, and one drop-in bug fix — plus **one behavior change** to `AUTH_STATE_CHANGED.display_name`
> (see the `Changed` section below, read it first). The internal `versionName` (`X-SDK-Version`,
> `1.3.0`) is unchanged. 詳見
> [`docs/release/v4.3.0-tag-runbook.md`](../docs/release/v4.3.0-tag-runbook.md)、
> [真機 e2e 檢查表](../docs/release/v4.3.0-e2e-checklist.md) 與
> [release notes](../docs/release-notes/v4.3.0.md)。

### Changed（⚠️ 行為變更 — 唯一「不改碼但行為會變」的一條，請先讀）

- **⚠️ `AUTH_STATE_CHANGED` 的 `display_name` 語意收斂為「使用者自己選定的名字；未選定時為空字串 `""`」**
  （`9a5bb811`，iOS + Android dual）。**Android 側的實際變化**：`clearUser()` 原本**根本沒帶**
  `display_name` 這個 key（消費端解為 `""`，且與 `tools/event-codegen/events.json` 宣告的必填
  `"display_name": "string"` **契約不完整**）；本版**補上 key**，值為 `""`（或訪客自選暱稱）。
  `setUser` / `state == "logged_in"` 的既有行為**完全不變**。
  - **與 iOS 的差異**：iOS 是從回填系統預設名 `"Guest_4F2A"` 改為 `""`（行為實質改變）；Android 是從
    「沒有 key」改為「有 key 且為空字串」（**解出來的值不變、契約補齊**）。因此 **Android host 受影響的
    可能性遠低於 iOS**——若你原本就對缺 key 做預設空字串處理，本版對你是無感的。
  - **為什麼**：turnkey 的暱稱閘判定是「未登入且 `display_name` 為空 → 要求先設暱稱」。iOS 因為回填了
    非空的預設名，讓「登入過又登出」的訪客被判成「已設過名」，**連留言都不會被要求設暱稱**。
    Android 原本行為才是對的，本版把兩端語意統一並補齊 Android 的 key。
  - **非源碼破壞**：事件名稱、參數 key、參數型別、公開方法簽名**皆不變**，重新編譯不會壞——故仍走 minor。
  - **host 因應**：若你在登出 / 訪客狀態下拿 `display_name` 當「畫面上要顯示的名字」直接用，
    **MUST 自行 fallback**（值為空時改用你自己的訪客預設稱呼，或引導使用者取名）。
  - **明確不受影響：`resolvedDisplayName`** —— 聊天 wire 送出用的名字**仍保留 `Guest_XXXX` fallback，
    一字未改**。留言送出後顯示的名字不會變空白；變的只有 `AUTH_STATE_CHANGED` 帶給你的那個值。

### Added（新公開面，皆 additive、源碼相容、無 breaking）

- **`AWARD_CLAIM_RESULT` params 由 4 key 擴為 10 key**（`c23888f7`，parity iOS `a1be0fd2`；codegen 描述
  `a8adb6ad`）——新增 `winner_id` / `event_title` / `award_name` / `award_expiration` /
  `award_image_url` / `award_stock`；既有 `status` / `award_type` / `event_id` / `award_code` 的語意與
  觸發時機**完全不變**（**純新增 key、向後相容**）。欄位分兩類——**記憶體來源**（`status` /
  `award_type` / `winner_id` / `event_title`，成功失敗都可靠）與 **API 回應來源**（其餘六個，僅成功才
  有）；nil / 空字串的 key **整個省略**；失敗只帶記憶體來源欄位；`award_stock` 含 `0`（＝無庫存）；
  `award_code` / `award_expiration` 僅折扣型獎品。**SDK 領獎成功後不導頁、不渲染**，資訊交 host 處理。
- **`CART_ADD_REQUEST` 新增選填 `award_winner_id`**（`cedea84d`，parity iOS `809741a7`；codegen 描述
  `dd57ae54`）——本筆加購由獎品領獎觸發時才帶，值＝中獎票券 id（同 `AWARD_CLAIM_RESULT` 的
  `winner_id`）；非獎品觸發時**整個省略 key**。typed accessor `LBCartAddRequest.awardWinnerId`
  **刻意為 optional**（缺 key → `null`，不退空字串）。
- **view-model 層新增帶 email 的領獎提交入口**（`c3e09d08`，parity iOS `f1bfb841`）—— 含 email 驗證純
  函式、`submitInFlight` 送出中狀態、`dismissClaim()`。**舊 EMAIL-LESS 入口 deprecated 但保留、源碼相容。**

### Fixed / drop-in behavior（reference-ui + turnkey，drop-in `LivebuyPlayer` 使用者自動生效）

- **中獎領獎補 email 欄位 → turnkey 內建領獎 sheet 改為四階段流程**（`cb60d95c`，parity iOS
  `62133e9c`）—— 由「單頁通知型 sheet」改為 `claim`（填 email）→ `confirmSubmit` / `confirmClose`
  （二次確認）→ `submitting`（送出中）→ `done` / `fail`。**修好一整類「中獎領取失敗」**：core 領獎路徑
  `email` **必填**，而舊 sheet 不收 email，host 未攔截又沒有 email 時 SDK fail-fast、**連領獎請求都沒送
  出**，訪客沒有任何地方能填。關閉為**純 dismiss**（中獎票保留、徽章不變、可再次領取）；fail 卡顯示
  通用錯誤文案（後端不區分失敗原因）。另修好 view-model 讀錯 key 導致 `claimedWinnerId` 取不到值的
  bug（`d73da5ea`，改讀正確的 `winner_id`）。email 為**純聯絡用、非識別鍵**（後端已確認）：填錯不構成
  領獎失敗、同一 email 可領多個獎、登入態可預填會員 email 但應保持可編輯。**訪客確實能參加、中獎、
  領獎**，訪客中獎後才登入**不會掉票**。
- **商品獎品領獎成功後自動加入購物車**（`cedea84d`）—— `award_type == "product"` 的獎品領獎成功後
  SDK 自動加購，該筆領獎共派**兩個事件**：`AWARD_CLAIM_RESULT`（claim 成功即派）→ `CART_ADD_REQUEST`
  （addcart 成功後派）。**discount 型完全不受影響**（只有一個事件，行為一字未改）。加購失敗時獎品
  **仍算領到**（`status` 維持 `claimed`）且依既有契約**不派任何事件**——host 判斷方式＝收到
  `AWARD_CLAIM_RESULT(claimed, award_type=product)` 卻沒有配對的 `CART_ADD_REQUEST`；此情境下 host 只有
  獎品名稱與圖片、**沒有 host 側商品 id**，無法自行補進自家車（刻意的最小對外面積取捨）。獎品加購
  **豁免 30 秒防重複建單窗口**、且**不送**加購轉換埋點（0 元獎品不是加購轉換）。
- **加入活動 CTA 套用與留言一致的三層閘**（`640a40eb`，parity iOS `efcd06a1`）—— 修好「**沒設暱稱卻能
  參加抽獎**」：參加活動本質上就是送一則帶 `event_id` 的口令留言，卻沒有任何閘。現在 drop-in 的加入活動
  CTA 走 ①登入閘（依 `sdkConfig` 訪客留言開關）→ ②暱稱閘（未登入且沒自選過暱稱）→ ③通過才送出，
  並在閘攔截後**續作**（pending-join，完成登入 / 設暱稱後自動接續原動作）。閘攔截時**一併抑制 host
  觀察 callback**（`d33ce9d0`），讓「host 收到 join 通知」與「參加真的送出」的觸發條件收成 **iff**——
  host 不會再收到「假參加」訊號。
- **自動接播後重試會載到已播完那支**（`0b641c28`，Android-only 修復）—— core 自動接播下一支後，drop-in
  容器記的 shown video id 沒跟著同步，使用者一按重試就重新載入**已經播完的那支**。容器現在會在 core
  自動接播後同步該 id。

### Notes

- **未新增 / 移除 / 改名任何既有 host-facing public 符號**、無參數型別變更、無 wire 破壞。本版唯一需要
  host 留意的是上方 `Changed` 小節的 `display_name` 語意（Android 側影響面小於 iOS）。
- **發佈通道**：Pages `maven-metadata.xml` 為**累加**語意——本版上線後**八版並存**
  （3.1.3 / 3.2.0 / 3.2.1 / 3.2.2 / 4.0.0 / 4.1.0 / 4.2.0 / 4.3.0），舊版仍可解析。
- **RN / Flutter 本輪不發**（停在待發 `2.0.0`）；本版四個主題於其主線皆已落地，隨各自 2.0.0 出貨。

## [4.2.0] - 2026-07-22

> **Minor — no BREAKING, source-compatible.** Version aligned to the iOS SDK `v4.2.0` (cross-platform
> lockstep) and feature-equivalent on the shared changes. Adds the in-progress live-event (live giveaway)
> host-facing exposure (all parity with iOS), plus a batch of drop-in reference-ui fixes (turnkey
> giveaway "join" / real shop logos / spec-linked product-detail price & photo) and the `WIN_RECEIVED`
> dedup parity fix. The internal `versionName` (`X-SDK-Version`, `1.3.0`) is unchanged.

### Added（新公開符號，皆 additive、源碼相容、無 breaking）

- **`ACTIVE_EVENT_STARTED` notification event (in-progress live event / live giveaway)** — the SDK
  dispatches this when `POST /sdk/video/goods` returns an `event[]` entry it has not notified before
  (**fire-once per event id**; the dedup set is cleared on video switch). Params (flat):
  `{ id, title, keyword?, duration, surplus, award }` — `keyword` (the "join event" passphrase) is
  omitted when empty, `surplus` is a seconds snapshot at dispatch time (the host counts down locally
  from `duration` + the wall-clock time it received the event), and `award` reuses the winner
  `[{type, name, code}]` shape. **Does not carry `stayTime`** (a turnkey-internal dwell threshold).
  Lets the host draw its own event countdown / prize teaser / join-event entry point.
- **`LBActiveEvent` public model** — `{ id, title, keyword, award, duration, surplus, stayTime }`,
  produced via the `core/dto` → `core/mapper` route (not a Gson-decoded type, consistent with the other
  mapped public models). `LBVideoGoodsResponse.event` is promoted from internal to **public** alongside it.
- **`activeEvents()` public accessor** — returns a snapshot of the in-progress events in the current
  goods cache, covering the late-subscriber blind spot where a host that attaches mid-stream would miss
  the fire-once `ACTIVE_EVENT_STARTED` event.

### Fixed / drop-in behavior（reference-ui + turnkey，drop-in `LivebuyPlayer` 使用者自動生效）

- **Turnkey live-giveaway "join" (drop-in `LivebuyPlayer`)** — when the host does not intercept
  `EVENT_JOIN_INTENT`, the drop-in container now auto-sends the join passphrase comment (carrying
  `event_id` + a pure wall-clock `stay_time` that keeps counting in the background and resets per video),
  so the host needs no wiring to take part. The poll fires a fire-once `eventstay` per in-progress event
  each round. Mirrors iOS (both platforms ship together).
- **Shop logo now drawn as the real image (drop-in player header row + product-info panel shop row)** —
  both shop rows now render the real merchant logo (the gradient monogram chip drops to an always-drawn
  underlay placeholder rather than being the only presentation). Matches iOS / the info panel.
- **Product-detail sheet price / main photo follow the selected spec (drop-in `ProductDetailSheet`)** —
  after picking a spec, the **sale / original price** and the **main photo / zoom lightbox** now switch to
  that spec (previously the price stayed at the product level — a **misleading bug** — and the photo did
  not follow the spec); source validity and the drawn item share a single predicate. Mirrors iOS (both
  platforms ship together).
- **`WIN_RECEIVED` dedup set now cleared on video switch / unload (parity with iOS)** — the winner
  dedup set (`notifiedWinnerIds`) was not reset when switching video or unloading, so a re-entry /
  video switch could wrongly suppress a legitimate `WIN_RECEIVED`. It is now cleared to match the iOS
  behavior (fixes a long-standing four-platform parity gap, not a rename regression).

### Notes

- No new / changed **existing** public symbols; the newly added symbols are additive, so existing host
  code needs no changes. The ACTIVE_EVENT API is for headless-host consumption; the drop-in fixes take
  effect automatically for `LivebuyPlayer` / `LivebuyWidget` users.
- **`WIN_RECEIVED` params KDoc correction (no wire / behavior change)** — the event-registry winner
  params were corrected from a never-populated phantom `name` field to the actual wire `event_id` /
  `title` (the emit logic already sent `event_id` / `title`; only the generated KDoc was wrong from the
  stale source). The **dispatched params are unchanged** — hosts see no difference.
- **Accumulating distribution channel** — `3.1.3` / `3.2.0` / `3.2.1` / `3.2.2` / `4.0.0` / `4.1.0` /
  `4.2.0` coexist; hosts pinned to an older version are unaffected.
- Outward Maven `version` (`4.2.0`) stays decoupled from `:livebuy`'s internal `versionName`
  (`X-SDK-Version`, `1.3.0`); the two differing is normal.

---

## [4.1.0] - 2026-07-17

> **Minor — no BREAKING, source-compatible.** Version aligned to the iOS SDK `v4.1.0` (cross-platform
> lockstep) and feature-equivalent on the shared changes. Adds the `environment` data-API switch and the
> prerecorded-live live-edge fix (both parity with iOS), plus two Android-only reference-ui line-height
> tightenings. The internal `versionName` (`X-SDK-Version`, `1.3.0`) is unchanged.

### Changed

- **`configure(environment:)` now switches the data-API base URL too (previously `/stat` only)** —
  `LBEnvironment.DEVELOP` now switches both the `/stat` endpoint **and** the data-API base URL to
  `https://develop-admin.livebuy.tv/v1`; `PRODUCTION` (or omitted) keeps `https://api.livebuy.tv/v1`
  (**default behavior unchanged**). The switch takes effect through the single `APIClient.baseURL`
  chokepoint, covering every `/sdk/*` request (config / video / widget / poll / comments / event upload /
  config refresh). The `/sdk/config` local cache key is environment-scoped (`DEVELOP` gets a `_develop`
  suffix) so a prod / dev shared `shopId` cannot cross-pollute; `PRODUCTION` keeps the
  `lb_sdk_config_{shopId}` key so existing production caches upgrade seamlessly. **Only the URL changes,
  not the credentials** (a host switching to `DEVELOP` must supply its own dev credentials — the SDK ships
  none); the HMAC signing mechanism is unchanged (signs `apiKey` + `timestamp` only). Removed the unused
  `LOCAL_BASE_URL` dead code. **No new / renamed host-facing public symbols** (`LBEnvironment` cases
  unchanged — pure behavior extension of an existing parameter).

### Fixed

- **Prerecorded-live live-edge wall-clock anchor fix (fixes 3 bugs in one, drop-in `LivebuyPlayer`)** —
  prerecorded live (`liveStatus == 1`, IVS engine) previously lacked a wall-clock anchor and mistook the
  full-length `duration` for the live edge, causing three symptoms: (1) **after app background / PiP, the
  playhead froze on return to foreground and fell behind "now" without catching up to live** (the only
  user-reachable path); (2) **`isBehindLiveEdge` was misjudged as replay for the whole session** (LIVE
  badge lost, chat locked to replay mode); (3) **back-to-live jumped to the tail** (`performBackToLive`
  sought to `duration`). This version establishes a wall-clock anchor model: on the first begin-align it
  records `(anchorWallClock, anchorPosition = begin)`, and a pure function computes
  `expectedLivePosition = anchorPosition + max(0, now − anchorWallClock)` (wall clock keeps advancing in
  background / sleep); on foreground it re-aligns to live (seeks only when behind by >5s), `isBehindLiveEdge`
  compares against `expectedLivePosition`, and back-to-live seeks to `expectedLivePosition` (clamped to
  `duration`). The anchor persists for the whole session; re-align fires **only on background→foreground**
  (a foreground manual pause is left alone to avoid clashing with a deliberate scrub-back). Fixes a
  long-standing model defect (predates v4.0.0, not a rename regression). Mirrors iOS `35cd642e`
  (both platforms ship together).

- **Line-height tightened on two previously-missed reference-ui paths (Android-only)** — wrapped the
  floating live-entry card `LivebuyLiveEntry` and the manual-assembly entry `WidgetOverlayView` (covers
  carousel / grid / floating / minimized modes in one) in `ProvideTightText`, bringing them to parity with
  `LivebuyWidget` / `CollapsibleLivebuyPlayer` so the LIVE red pill / text line-spacing no longer reads
  loose on device. This is an Android Jetpack Compose-specific concern (`includeFontPadding` default);
  iOS renders correctly already and has no corresponding change.

### Notes

- No new / changed public symbols; existing host code needs no changes. All three fixes / the environment
  extension take effect automatically for drop-in `LivebuyPlayer` / `LivebuyWidget` users.
- **Accumulating distribution channel** — `3.1.3` / `3.2.0` / `3.2.1` / `3.2.2` / `4.0.0` / `4.1.0` coexist;
  hosts pinned to an older version are unaffected.
- Outward Maven `version` (`4.1.0`) stays decoupled from `:livebuy`'s internal `versionName`
  (`X-SDK-Version`, `1.3.0`); the two differing is normal.
- **environment smoke verified** — the develop `POST /sdk/config` returns HTTP 200 / inner code 200 with a
  valid `SDKConfig` body, confirming the base URL is correct, credentials valid, signature correct.

---

## [4.0.0] - 2026-07-16

> **⚠ MAJOR — BREAKING（品牌大小寫識別字改名）。** 全庫程式識別字由 `LiveBuy*` → `Livebuy*`（`liveBuy*` → `livebuy*`），與品牌顯示形（`Livebuy`）一致。**乾淨改名、無 `@Deprecated` alias**——自 `3.2.2` 升級者須一律改匯入的類別名。**不變**：Maven 座標 `tv.livebuy:livebuy` / `tv.livebuy:livebuy-ui` / `tv.livebuy:livebuy-reference-ui`、namespace `tv.livebuy.*`、內部 `versionName`（`X-SDK-Version` = `1.3.0`）、wire 行為。→ **host 的 Gradle 依賴行不變，只需改 `import` 進來的類別名。**

### Changed

- **公開型別改名 `LiveBuy*` → `Livebuy*`**（core `LivebuySDK` / `LivebuyEventListener` / `LivebuyPlayerView` / `LivebuyWidgetCore`、view-model `LivebuyUI`、reference-ui drop-in `LivebuyWidget` / `LivebuyPlayer` / `LivebuyLiveEntry` + 各 `*Config` / PiP helper / `LivebuyWidgetVisibility` 等）。
- **`AndroidManifest` 綁定的 Activity 改名**（`LivebuyPlayerActivity` / `LivebuyPlayerHostActivity`）——以 FQN 啟動它們的 host 須同步改（無 alias 可遮）。

---

## [3.2.2] - 2026-07-15

> **Patch — reference-ui-only, no BREAKING, core / view-model unchanged.** Version converges with the iOS SDK
> `v3.2.2` (both platforms cut 3.2.2 together, continuing the 3.2.0 / 3.2.1 pattern) — same number, different
> diff: both share the presenter-driven widget-cover fix and the `LivebuyWidgetVisibility` KDoc alignment,
> while iOS 3.2.2 additionally carries a PiP-pause foreground-resume fix that is **N/A on Android** (Android has
> no in-PiP pause control / seamless same-player continuation; the AVKit-restore defect is iOS-specific). Same
> number = same parity level (as in 3.2.1); each platform ships through its own channel (Android Maven / iOS
> SPM dist). The internal `versionName` (`X-SDK-Version`, `1.3.0`) is unchanged.

### Fixed

- **Home widget carousel preview yields the decoder when covered / minimized** — the drop-in
  `CollapsibleLivebuyPlayer` presenter now drives `setWidgetsCovered` by phase (fullscreen cover / minimized
  floating), so the home widget carousel preview stops contending with the player for the decoder when it is
  covered by a fullscreen player or shrunk to a floating window, and resumes when the widget becomes visible
  again. Matches iOS presenter routing.
- **`LivebuyWidgetVisibility` KDoc aligned to presenter-owned two paths** — doc comment updated to describe
  the presenter-owned two-path model, removing the stale `presentedVideo != null` example and the accepted
  over-pause framing so the documented behavior matches the presenter routing above (doc-comment only, no
  behavior change).

### Notes

- No new / changed public symbols; existing host code needs no changes. Both fixes take effect automatically
  for drop-in `LivebuyPlayer` / `LivebuyWidget` users.
- All three modules re-publish at `3.2.2` (they share a single outward `version`); `:livebuy` / `:livebuy-ui`
  AAR content is identical to `3.2.1` (== `3.2.0`) — only the coordinate version bumps.
- The channel is accumulating: `3.1.3` / `3.2.0` / `3.2.1` / `3.2.2` coexist; hosts pinned to an older
  version are unaffected.

---

## [3.2.1] - 2026-07-15

> **Patch — reference-ui-only, no BREAKING, core / view-model unchanged.** Version converges with the
> iOS SDK `v3.2.1` and is **behaviorally equivalent** to it (not the same diff: iOS v3.2.1 added
> background→foreground resume, which Android already had; this Android v3.2.1 adds PiP chrome-hiding and
> chat auto-stick, which iOS already had — after both ship, the two platforms match). Both fixes bring
> Android up to existing iOS behavior. The internal `versionName` (`X-SDK-Version`, `1.3.0`) is unchanged.

### Fixed

- **Picture-in-Picture renders video only** — the drop-in `LivebuyPlayer` now hides the entire overlay
  chrome (product card / chat / moments / subtitles) while in system PiP, matching iOS layer-based PiP's
  native video-only presentation; full chrome is restored on return to foreground. (Verified on API 29 device.)
- **Merged chat feed auto-stick to bottom** — new incoming messages push the feed up and keep it pinned to
  the bottom when the user is at the bottom, driven by a persistent `autoStick` intent rather than the
  instantaneous scroll position; scrolling away from the bottom no longer gets yanked back by new messages.
  Fixes "new messages don't push up" and aligns with iOS.

### Notes

- No new / changed public symbols; existing host code needs no changes. Both fixes take effect automatically
  for drop-in `LivebuyPlayer` / `LivebuyWidget` users.
- All three modules re-publish at `3.2.1` (they share a single outward `version`); `:livebuy` / `:livebuy-ui`
  AAR content is identical to `3.2.0` — only the coordinate version bumps.

---

## [3.2.0] - 2026-07-14

> **Minor — default flip (`/stat` opt-in → default-on), no BREAKING, source-compatible.** Version aligned
> to the iOS SDK `v3.2.0` (cross-platform lockstep) and feature-equivalent to the same-version iOS SDK.

### ⚠ Behavior change (read before upgrading): `/stat` analytics now default-on (was default-off)

`configure(...)`'s `enableStatReporting` default flips from `false` to `true`. After upgrading, a host that
does **not** pass `enableStatReporting` will **start sending** `/stat` (10 event types — view counts / shares /
add-to-cart / product impressions; endpoint `https://livebuy.tv/stat`, unsigned, form-urlencoded,
fire-and-forget). To keep it off, pass `configure(..., enableStatReporting = false)` (fully preserves the
headless no-op — nothing generated / persisted / sent). Safe to default-on because the `/stat` wire body
carries only `type` + video / goods `id` (+ a few flags) — **no PII, no device id, no ip** (backend derives
IP from `X-Forwarded-For`). This flips `/stat` only; `enableConversionAttribution` (Meta attribution ids
`fbp` / `fbc` = PII) stays opt-in / default-off. ATT / GDPR consent remains the host's responsibility — a
strict-compliance host should explicitly pass `enableStatReporting = false`.

### Added

- **Native `/stat` analytics subsystem (10 types)** — the SDK emits view / share / add-to-cart / product
  impression stats natively, including `person_time` (watch duration) and `person_duration` (foreground dwell)
  timers. **Default-on** (see behavior change); endpoint selectable to develop.
- **`configure(..., enableStatReporting: Boolean = true, environment: LBEnvironment = LBEnvironment.PRODUCTION, enablePowerProfileAdaptation: Boolean = true)`**
  — three new parameters, all with defaults (existing call sites unaffected).
- **New `LBEnvironment`** (`PRODUCTION` / `DEVELOP`) — global environment selector; currently switches the
  `/stat` endpoint (`DEVELOP` → `https://develop.livebuy.tv/stat`). Endpoint-only; does not change whether
  stats are sent or the wire body / dedupe / timer / no-HMAC contracts.
- **`notifyPictureInPictureModeChanged`** (public) — host forwards from the Activity's
  `onPictureInPictureModeChanged`, closing the View-mode PiP gap.
- **`LBEvent.POWER_PROFILE_CHANGED`** constant (emit logic is a follow-up; not emitted in this version).

### Fixed

- **Live heat optimization** — thermalStatus-aware auto-throttle (quality cap + polling backoff scaled by
  temperature tier), the two live 5s polls coalesced onto a single loop tick (radio-wakeup power saving), and
  a screen-aware quality cap that lowers live-decode heat. The reference-ui winner pulse ring throttles by
  power profile.
- **Widget preview / player background power** — app background (`ON_STOP`) pauses the fullscreen player and
  widget carousel preview; off-screen widgets pause decoding; a widget covered by a fullscreen player pauses
  the underlying preview — resuming on foreground / visibility. Eliminates ~150% background CPU heat.
- **`LivebuyPlayerView.unload()` idempotency guard** — repeated `unload()` no longer re-dispatches the end
  event (aligns with iOS).
- **Wire field null tolerance** — 4 nullable wire fields tolerated to remove mapper NPEs (aligns with iOS).

### Changed

- **onsale product-card dead code removed** — unused product-launch card producer / card code cleaned up
  (no behavior change).

### Notes

- **Accumulating distribution channel** — `3.1.3` and `3.2.0` coexist in the channel; hosts pinned to
  `3.1.3` are unaffected.
- Outward Maven `version` (`3.2.0`) is decoupled from `:livebuy`'s internal `versionName` (`X-SDK-Version`);
  the two differing is normal.

---

## [3.1.3] - 2026-07-10

> **First release published through the remote mirror channel.** The version is aligned to the iOS SDK
> `v3.1.3` (cross-platform lockstep — Android and iOS cut `3.1.3` together) and is feature-equivalent
> to the same-version iOS SDK. No BREAKING changes.

### Added

- **Remote distribution channel** — the SDK is now consumable from a public, organization-owned mirror
  repository (`ariesweng/livebuy-android-sdk`) as a static Maven repository served over GitHub Pages.
  Consumers add `maven { url = uri("https://ariesweng.github.io/livebuy-android-sdk/") }` and declare
  `tv.livebuy:livebuy-reference-ui:3.1.3` — no `includeBuild` / composite build required.
- **`LBChannel.begin: Int?`** — prerecorded-live late-join alignment (seconds); non-null only for the
  prerecorded-live case, `null` otherwise. The public constructor gains `begin: Int? = null` (source-compatible).
- **Template-layer `setMuted` / `toggleMute`** are now public, plus default-unmuted playback parity —
  the drop-in containers wire these automatically.
- **Tier 2 unified add-to-cart** — `CART_ADD_REQUEST` forwards `goods_no` / `specification_no`.
- **Pre-configure identity methods are safe no-ops** — calling `setUser` / `clearUser` /
  `setGuestNickname` before `configure()` no longer throws (parity with iOS).

### Fixed

- **LIVE pinned product card close button** no longer bubbles to open the product detail; the close (X)
  dismisses the card, tapping the card body still opens detail.
- **EndScreen "shuffle" (換一批)** now cycles the local recommendation window instead of accidentally
  starting playback of a video.
- **Merged chat history cap 50 → 500**, and chat / activity feeds now retain independently (chat 500 /
  activity 200) so a burst of activity rows no longer evicts chat messages; re-entering restores history.
- **EndScreen recommended-video cards** gain a live-gated cover image + preview animation.
- **In-progress live experience** — product share entry is hidden (design R12), hold-to-pause gesture is
  suppressed (replay / VOD still pausable), and the chat feed auto-scrolls to the newest message on mount.
- **Product images** reload correctly on URL change and clear stale bitmaps during video switch (no one-frame flash).
- **Variant chips** now flex-wrap and show long option text in full (previously clipped).
- **Collapsible player thumbnail** stays in sync when core auto-advances to the next VOD.
- **Chat composer** send button and keyboard Send both submit; chat message line-height tightened.

### Changed (core)

- **System PiP locks the native seek bar for in-progress live** — scrub / fast-forward / rewind are
  disabled while a live stream is in Picture-in-Picture (headless invariant restored).
- **`live_end` tolerates Int / numeric-string wire values.**

### Notes

- **minSdk 24.** Prebuilt AARs are backward compatible — consumers on newer toolchains (AGP 8.7.3 /
  Kotlin 2.0.21 / Gradle 8.9) consume the SDK without the SDK raising its own toolchain
  (AGP 8.2.2 / Kotlin 1.9.22 / Gradle 8.6 / compileSdk 34 stay fixed).
- AWS IVS Player native libs (`libplayercore.so`, arm64-v8a / armeabi-v7a / x86 / x86_64) arrive
  transitively via `com.amazonaws:ivs-player:1.52.0` (resolved from the consumer's `mavenCentral()`);
  the APK grows accordingly.
