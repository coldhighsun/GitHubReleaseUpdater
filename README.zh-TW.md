<div align="center">

# GitHubReleaseUpdater

[![CI](https://github.com/coldhighsun/GitHubReleaseUpdater/actions/workflows/ci.yml/badge.svg)](https://github.com/coldhighsun/GitHubReleaseUpdater/actions/workflows/ci.yml)
[![codecov](https://codecov.io/gh/coldhighsun/GitHubReleaseUpdater/branch/main/graph/badge.svg)](https://codecov.io/gh/coldhighsun/GitHubReleaseUpdater)
[![NuGet](https://img.shields.io/nuget/v/GitHubReleaseUpdater.svg?label=nuget)](https://www.nuget.org/packages/GitHubReleaseUpdater)
[![NuGet Downloads](https://img.shields.io/nuget/dt/GitHubReleaseUpdater.svg)](https://www.nuget.org/packages/GitHubReleaseUpdater)
[![Latest Release](https://img.shields.io/github/v/release/coldhighsun/GitHubReleaseUpdater)](https://github.com/coldhighsun/GitHubReleaseUpdater/releases/latest)
[![Latest Pre-release](https://img.shields.io/github/v/release/coldhighsun/GitHubReleaseUpdater?include_prereleases&label=pre-release)](https://github.com/coldhighsun/GitHubReleaseUpdater/releases)
[![Open Issues](https://img.shields.io/github/issues/coldhighsun/GitHubReleaseUpdater)](https://github.com/coldhighsun/GitHubReleaseUpdater/issues)
[![Open PRs](https://img.shields.io/github/issues-pr/coldhighsun/GitHubReleaseUpdater)](https://github.com/coldhighsun/GitHubReleaseUpdater/pulls)
[![Last Commit](https://img.shields.io/github/last-commit/coldhighsun/GitHubReleaseUpdater)](https://github.com/coldhighsun/GitHubReleaseUpdater/commits/main)
[![GitHub Stars](https://img.shields.io/github/stars/coldhighsun/GitHubReleaseUpdater?style=flat)](https://github.com/coldhighsun/GitHubReleaseUpdater/stargazers)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](https://github.com/coldhighsun/GitHubReleaseUpdater/blob/main/LICENSE)
[![.NET](https://img.shields.io/badge/.NET-10.0-512BD4?logo=dotnet)](https://dotnet.microsoft.com/)

[English](https://github.com/coldhighsun/GitHubReleaseUpdater/blob/main/README.md) | [简体中文](https://github.com/coldhighsun/GitHubReleaseUpdater/blob/main/README.zh-CN.md) | 繁體中文

</div>

---

零相依性的 .NET 10 類別庫，把 GitHub Releases 作為應用程式的更新來源：**檢查新版本 → 選擇資產 → 帶進度下載 → SHA‑256 驗證 →（可選）執行安裝程式**。

支援 github.com 與 GitHub Enterprise Server，支援匿名與 Token 存取（私有儲存庫 / 更高的速率限制額度）。不負責解壓縮、取代檔案與重新啟動，這些由呼叫端（或被啟動的安裝程式）決定。

發行說明與破壞性變更請見 [CHANGELOG.md](CHANGELOG.md)。

## 專案結構

| 專案 | 說明 |
|---|---|
| `src/GitHubReleaseUpdater` | NuGet 類別庫 |
| `samples/GitHubReleaseUpdater.Cli` | 主控台範例：檢查與下載 |
| `tests/GitHubReleaseUpdater.Tests` | 單元測試（僅使用 HTTP 樁，不存取網路） |

## 安裝

```bash
dotnet add package GitHubReleaseUpdater
```

## 環境需求

.NET 10 或更高版本。

## 快速開始

```csharp
using GitHubReleaseUpdater;
using GitHubReleaseUpdater.Assets;

using var updater = new ReleaseUpdater(new UpdaterOptions
{
    Owner = "cli",
    Repo = "cli",
    CurrentVersion = "2.90.0",
    Token = Environment.GetEnvironmentVariable("GITHUB_TOKEN"),    // 可選
    // BaseUrl = new Uri("https://ghe.example.com/api/v3/"),       // GitHub Enterprise 時設定
    AssetSelector = new PatternAssetSelector("gh_{version}_windows_amd64.zip"),
});

var check = await updater.CheckForUpdateAsync();   // 不會擲出例外（取消除外）
if (!check.Success)
{
    Console.WriteLine($"Check failed: {check.Error}");
    return;
}

if (check.IsUpdateAvailable)
{
    Console.WriteLine($"New version {check.Update!.Version}: {check.ReleaseNotes}");

    var progress = new Progress<DownloadProgress>(p => Console.Write($"\r{p.Percentage:0.0}%"));
    var file = await updater.DownloadAsync(check, downloadDir, progress);

    Console.WriteLine($"{file.FilePath}  sha256={file.Sha256}  verified={file.Verified}");
}
```

目前版本通常取自正在執行的應用程式：`SemanticVersion.TryFromAssembly(typeof(App).Assembly, out var current)` 會讀取 `AssemblyInformationalVersion`。

## 核心概念

| 型別 | 作用 |
|---|---|
| `ReleaseUpdater` | 門面：`CheckForUpdateAsync()`、`ListAssets()`、`DownloadAsync()`、`LaunchInstallerAsync()`、`DownloadAndLaunchInstallerAsync()`。 |
| `UpdaterOptions` | `Owner`/`Repo`/`CurrentVersion` 必填。可選：`Token`、`BaseUrl`、`IncludePrerelease`、`TagPrefix`、`AssetSelector`、`ChecksumProvider`、`RequireChecksum`、`HttpClient`、`Timeout`、`LastCheckStore`、`MinimumCheckInterval`、`Download*` 重試/續傳選項、`AssetUrlRewriter`、`InstallerLauncher`、`TimeProvider`。 |
| `UpdateCheckResult` | 檢查結果：`Success`/`Error`、`LatestVersion`/`Release`、`Throttled`，以及 `Update`（當且僅當有可用更新時非 null）。 |
| `SemanticVersion` | 精簡版 SemVer 2.0，容忍 `v` 前綴、省略 patch（`1.2`）與自訂 `TagPrefix`。 |
| `IAssetSelector` | `RuntimeAssetSelector`（預設，依目前 OS/架構比對）、`PatternAssetSelector`（萬用字元 + 預留位置 `{os}` `{arch}` `{rid}` `{version}` `{tagversion}` `{tag}`）、`DelegateAssetSelector`（自訂述詞）。 |
| `IChecksumProvider` | `ReleaseChecksumProvider`（預設：`<asset>.sha256` → `SHA256SUMS`/`*checksums.txt` → GitHub `digest`）、`StaticChecksumProvider`、`NoChecksumProvider`。 |
| `IGitHubReleaseClient` | GitHub API 抽象層，可注入以供測試或自訂傳輸。 |
| `ILastCheckStore` | 可選的持久化介面，用於節流與略過版本：`InMemoryLastCheckStore`、`JsonFileLastCheckStore(path)`，或自行實作。 |

## 版本判定

- `IncludePrerelease = false`（預設）：呼叫 `/releases/latest`（不含 prerelease 與 draft）。
- `IncludePrerelease = true`：取得最近 `ReleaseScanCount`（預設 30）筆 release，選出 SemVer 最高者；略過 draft 與無法解析的 tag（後者記錄在 `SkippedTags`）。
- 僅當 `latest > current` 且該版本未被記錄為已略過時，`IsUpdateAvailable` 才為真。

## 節流與略過版本

預設不節流。設定 `LastCheckStore` 與 `MinimumCheckInterval` 即可啟用：

```csharp
var options = new UpdaterOptions
{
    Owner = "cli", Repo = "cli", CurrentVersion = "2.90.0",
    LastCheckStore = new JsonFileLastCheckStore(Path.Combine(dataDir, "update-state.json")),
    MinimumCheckInterval = TimeSpan.FromHours(24),
};
```

- 時間窗內的檢查會直接回傳 `Throttled == true`，不會請求 GitHub。
- 記錄檢查時間失敗不會丟棄檢查結果，例外見 `LastCheckStoreError`。
- `SetSkippedVersionAsync(version)` / `ClearSkippedVersionAsync()` 用於略過或恢復某個版本（它仍會出現在 `LatestVersion` 中）。
- 使用者主動按下「立即檢查」時，可用 `CheckForUpdateAsync(bypassSkippedVersion: true, bypassThrottle: true)`。

## 自動更新流程（`GitHubReleaseUpdater.AutoUpdate`）

`UpdateController` 是與 UI 無關的狀態機：背景檢查（首次 30 秒後，之後每 24 小時）、同一版本只通知一次、安裝前詢問、下載、啟動安裝程式。由你實作 `IUpdatePresenter`（系統匣氣泡、訊息方塊、關閉應用程式等）；每個成員都有什麼都不做的預設實作，因此在你詢問使用者之前不會安裝任何東西。

```csharp
var controller = new UpdateController(updater, new MyPresenter(), new UpdateControllerOptions
{
    IsAutoCheckEnabled = () => settings.CheckForUpdates,
    InstallerLaunchOptions = InstallerLaunchOptions.InnoSetupSilent,
});
_ = controller.RunAsync(shutdownToken);       // 背景迴圈
await controller.CheckAsync(manual: true);    // 「檢查更新」按鈕
await controller.InstallAsync();              // 「更新至 x.y.z」
```

- **狀態：** `Idle`、`Checking`、`UpToDate`、`Available`、`Failed`、`Installing`、`Downloading`、`Downloaded`；每次變化都會觸發 `Changed`。`LastFailure`（`Stage`：檢查、下載或安裝；`Error`；`UserInitiated`）與 `Progress`（及 `ProgressChanged`）提供最近一次的失敗與下載進度，`LastError` 是其中的例外。自動檢查失敗時 `UserInitiated` 為 false，應用程式通常不會顯示。
- `CanDownload`、`CanInstall`、`IsBusy` 表示此刻呼叫 `DownloadAsync()` / `InstallAsync()` 會做什麼，介面可以直接繫結，不必自行從 `State` 推斷。
- **手動檢查**會略過節流與已略過的版本；在自動檢查期間收到的手動檢查會在其結束後立即執行。`SkipVersionAsync()` 會把找到的版本記為已略過。
- `DownloadAsync()` 提前下載並驗證；之後 `InstallAsync()` 直接啟動安裝程式，不會再下載。
- 比目前版本新、但沒有相符安裝套件的發行版會停在 `Available`，`HasInstaller == false`——只在 `HasInstaller` 為 true 時才顯示安裝入口。
- `LaunchInstaller = false` 用於非安裝程式的套件（如壓縮檔）：下載並驗證後交給 `IUpdatePresenter.PackageDownloaded`。
- `BeforeInstallAsync` 在安裝程式啟動前執行（如儲存狀態）。`BeforeInstallMustSucceed = true` 讓它的失敗中止安裝，`InstallNotStartedAsync` 則在安裝程式隨後沒有啟動（拒絕提升權限、啟動失敗、取消）時復原它，耗時受 `InstallNotStartedTimeout` 限制。`WatchInstaller = true` 會等待安裝程式處理程序結束。
- `CleanDownloadDirectory = true` 會刪除先前的下載（只對專用目錄啟用）；`DownloadDirectory` 預設為系統暫存目錄下的資料夾。
- **預設要求驗證通過**（`RequireVerifiedDownload`）：無法驗證的安裝程式不會被啟動。
- `AskToInstallAfterManualCheck = false` 讓手動檢查只查詢不詢問；`SkipChecksWhileUpdateKnown = true` 讓背景輪次在已知有新版本時不再重複檢查。
- **Inno Setup 靜默更新並重新啟動應用程式：** 使用 `InstallerLaunchOptions.InnoSetupSilent`，在 `IUpdatePresenter.InstallerStarted` 中關閉應用程式，並且不要替啟動應用程式的 `[Run]` 項目加上 `skipifsilent`。追加參數：`InnoSetupSilent.WithArguments("/CLOSEAPPLICATIONS")`。
- 展示層、`Changed` 處理常式、`IsAutoCheckEnabled` 擲出的例外會交給 `UpdateControllerOptions.OnError`。請在同一個執行緒（通常是 UI 執行緒）呼叫控制器。

## 下載

- 以串流寫入 `<name>.partial` 後以原子方式重新命名；`Content-Length` 與實際位元組數不符時擲出 `UpdaterException`。
- 已知雜湊時，在移動到目標位置前先驗證，不符則丟棄並擲出 `ChecksumMismatchException`；沒有雜湊時 `DownloadResult.Verified = false`（`RequireChecksum = true` 則在傳輸前直接失敗）。
- 私有儲存庫的資產透過 API + Token 下載。
- **重試：** 暫時性故障（I/O 錯誤、逾時、回應本文被截斷或停滯）會以指數退避重試——`DownloadMaxRetryAttempts`（預設 2）、`DownloadRetryDelay`（預設 1 秒）、`DownloadIdleTimeout`（預設 30 秒，`null` 為無限等待）。檢查碼不符、磁碟錯誤、取消不會重試。
- **續傳：** 中斷的下載透過 HTTP Range 續傳，由 `<name>.partial.meta` 附屬檔案記錄歸屬；屬於其他資產的部分檔案會被丟棄。`DownloadAllowResume = false` 時一律從頭開始，且不殘留部分檔案。
- **逾時：** `UpdaterOptions.Timeout`（預設 10 秒，`null` 則依賴 `HttpClient.Timeout`）限制每次 API 呼叫及等待資產回應標頭的時間，逾時會擲出 `TimeoutException`。有效範圍為 1 毫秒到約 49.7 天。
- **HttpClient：** `HttpClient` 留空時使用處理序層級的共用執行個體，因此每次檢查都建立新的 `ReleaseUpdater` 也沒有問題。

### 鏡像

GitHub 的下載伺服器很慢或遭封鎖時，可用 `AssetUrlRewriter` 把安裝套件的下載位址對應到另一個位址：

```csharp
AssetUrlRewriter = url => new Uri("https://mirror.example.com/" + url),   // 回傳原位址則照常下載
```

只有安裝套件會從鏡像下載，且僅在已知檢查碼時；Token 不會傳給鏡像，檢查碼與發行資訊仍來自 GitHub。鏡像失敗或內容無法使用時，會改從 GitHub 下載一次。傳入自己的 `IGitHubReleaseClient` 時此選項會被忽略（請改設 `GitHubReleaseClient.AssetUrlRewriter`）。

## 選擇資產

`RuntimeAssetSelector` 從不「猜測」：像 `MyApp-Setup-1.2.3.exe` 這種既不含作業系統也不含架構的檔名不會被選中。只發佈一個不帶平台名稱的安裝程式時，請用 `new RuntimeAssetSelector { AllowUnknownPlatform = true }` 或 `new PatternAssetSelector("*Setup*.exe")`。

要讓使用者自己選擇平台，可列出資產：

```csharp
foreach (var a in updater.ListAssets(check))   // 預設不含檢查碼/簽章檔案
    Console.WriteLine($"{a.Asset.Name,-40} os={a.Platform.Os ?? "?"} arch={a.Platform.Arch ?? "?"} {(a.MatchesCurrent ? "<- 目前這台機器" : "")}");

var chosen = updater.ListAssets(check).First(a => a.Platform is { Os: "linux", Arch: "arm64" });
await updater.DownloadAsync(check.Release!, chosen.Asset, downloadDir);
```

`AssetPlatformDetector.Detect(name)` 會回傳 `AssetPlatform`（`Os`、`Arch`、`Rid`），未辨識出的部分為 `null`。若要為其他平台自動挑選，可用 `new RuntimeAssetSelector(new RuntimeInfo("linux", "arm64"))`。

## 執行安裝程式

下載並驗證通過後，本程式庫可以透過系統 Shell 啟動 `.exe`/`.msi`（照常跳出 UAC）並立即返回，由安裝程式自行關閉並重新啟動你的應用程式。

```csharp
using GitHubReleaseUpdater.Installation;

// 一步完成：下載 + 驗證 + 啟動。
await updater.DownloadAndLaunchInstallerAsync(check, downloadDir, InstallerLaunchOptions.InnoSetupSilent, progress);

// 或分兩步：
var file = await updater.DownloadAsync(check, downloadDir, progress);
await updater.LaunchInstallerAsync(file, new InstallerLaunchOptions { Arguments = "/S", RequireVerified = true });
```

- `InstallerLaunchOptions`：`Arguments`、`WorkingDirectory`、`RequireVerified`；預設組合 `InnoSetupSilent`、`InnoSetupVerySilent`。
- 下載失敗、被取消或未通過驗證時不會啟動安裝程式。啟動前會重新計算雜湊，下載後被改動的檔案不會被執行（擲出 `ChecksumMismatchException`）。
- 透過 `UpdaterOptions.InstallerLauncher` 可自訂或取代啟動方式。
- **簽章檢查：** 檢查碼來自同一個發行版，能修改發行版的人可以把兩者一併改掉。設定 `UpdaterOptions.InstallerVerifier` 可在安裝程式啟動前再檢查一次，被拒絕的不會啟動（擲出 `InstallerVerificationException`，附帶 `Reason`）。`UpdateController` 在下載完成後立刻檢查一次（只下載不啟動，即 `LaunchInstaller` 關閉時也會檢查），被拒絕的套件不會被提供，啟動前再檢查一次。`AuthenticodeInstallerVerifier` 以作業系統檢查 Windows 安裝程式的 Authenticode 簽章，並可用 `ExpectedSubjects`（簽署憑證的完整主體名稱，如 `CN=Contoso Ltd, O=Contoso Ltd, L=Redmond, C=US`——固定發行者的慣用做法，因為只看通用名稱並不唯一，而指紋每次更新憑證都會改變）、`ExpectedPublishers`（只比對通用名稱）或 `ExpectedThumbprints`（SHA-1 或 SHA-256）限定簽署者；給定的每一類都必須相符，都不設定則任何人的有效簽章都會通過。在 Windows 上，檔案從雜湊檢查開始一直以唯讀方式保持開啟，直到安裝程式啟動，因此中途無法被取代（其他系統上 .NET 的檔案共用只是建議性的，請保持下載目錄為私有）。被驗證器拒絕的安裝程式會被刪除，同一個資產不會再次下載（見 `IsInstallerRefused`）；手動檢查可以再試一次。不做線上撤銷檢查。在其他系統上它會拒絕一切（見 `AuthenticodeInstallerVerifier.IsSupported`），因此只在 Windows 上設定。其他簽章方案可自行實作 `IInstallerVerifier`。

## 例外

均衍生自 `UpdaterException`：`GitHubApiException`（`StatusCode`、`IsRateLimited`、`RateLimitResetAt`）、`AssetNotFoundException`（`AvailableAssets`）、`ChecksumMismatchException`（`Expected`/`Actual`）、`InstallerLaunchException`（`FilePath`、`IsUserCancelled`）、`InstallerVerificationException`（`FilePath`、`Reason`）。

`CheckForUpdateAsync()` 會攔截所有例外並透過 `Success`/`Error` 回報；只有呼叫端主動取消才會擲出 `OperationCanceledException`。`DownloadAsync()` 會擲出例外。

## 範例 CLI

```bash
dotnet run --project samples/GitHubReleaseUpdater.Cli -- check --owner cli --repo cli --current 1.0.0
```

```bash
dotnet run --project samples/GitHubReleaseUpdater.Cli -- download --owner cli --repo cli --current 1.0.0 --asset "gh_{version}_windows_amd64.zip" --require-checksum --out ./downloads
```

其他參數：`--token`、`--base-url`、`--prerelease`、`--tag-prefix`、`--sha256`、`--no-verify`。

## 建置與測試

```bash
dotnet build
dotnet test      # 僅使用 HTTP 樁，不存取網路
dotnet pack src/GitHubReleaseUpdater -c Release
```

`dotnet test` 透過 [Microsoft.Testing.Platform](https://aka.ms/testingplatform)（MTP）執行，設定見 `global.json`。

## 授權

MIT
