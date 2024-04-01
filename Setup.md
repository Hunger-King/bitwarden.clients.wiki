本次專案建立翻譯流程與測試網站，使用 Weblate 與 Github 搭建翻譯平台，協助譯者與校閱者在翻譯、校閱過程中的溝通與作業。

## 工作平台簡介

### Weblate

Weblate 主要是整合版本控制（如：git）在網頁介面上編輯的翻譯工具且支援多格式的輸出，並可共用字彙庫，方便譯者達成翻譯一致信。

Weblate 使用 GNU GPLv3+ 方式授權釋出，本次專案使用「自行架設」方案建構翻譯平台。https://weblate.org/zh-hant/hosting/

目前主要開源軟體在地化使用 weblate 為翻譯平台：openSUSE, Mattermost, F-Droid, Tor Project … 與約 900 開源專案使用。https://hosted.weblate.org/projects/

### Github

GitHub 是一個線上軟體原始碼代管服務平台，使用 Git 作為版本控制軟體並支援建立私有倉庫。


## 翻譯平台建構

本次專案使用 Weblate (docker-compose) 版本建立，並依軟體基本需求，在 AWS EC2 建立一個 t4g.medium instance、Ubuntu 22.04.1 LTS（20 GB），並全程連線使用 TLS1.3（憑證發行商 Let's Encrypt）確保資料傳遞安全與避免網絡連線被攔截和竄改。

* AWS EC2：t4g.medium
* OS/Arch: Ubuntu 22.04.1 LTS, linux/arm64
* Docker Engine - Community: 20.10.21
* Weblate (docker-compose): 4.14.2 https://github.com/WeblateOrg/docker-compose

### Weblate 下載

本次專案使用 weblate (docker compose) 版本，可直接使用 git 將此版本下載。

```bash
git clone https://github.com/WeblateOrg/docker-compose.git
cd docker-compose
```

### Weblate 設定檔

調整以下設定檔至合適的資訊：

```yaml
version: '3'
services:
  weblate:
  image: weblate/weblate:latest
  ports:
    - 127.0.0.1:8787:8080
  environment:
    WEBLATE_DEBUG: 0
    WEBLATE_ADMIN_EMAIL: {admin mail}
    WEBLATE_ADMIN_PASSWORD: {admin password}
    WEBLATE_SERVER_EMAIL: {server admin mail}
    WEBLATE_DEFAULT_FROM_EMAIL: {sender mail}
    WEBLATE_EMAIL_HOST: email-smtp.us-east-1.amazonaws.com
    WEBLATE_EMAIL_HOST_USER: {AWS SES API Token}
    WEBLATE_EMAIL_HOST_PASSWORD: {AWS SES API Key}
    WEBLATE_TIME_ZONE: "Asia/Taipei"
    WEBLATE_SITE_DOMAIN: {website domain}
    WEBLATE_ENABLE_HTTPS: 1
    WEBLATE_REGISTRATION_OPEN: 0
    WEBLATE_WORKERS: 1
    CELERY_MAIN_OPTIONS: --concurrency=1
    CELERY_NOTIFY_OPTIONS: --concurrency=1
    CELERY_TRANSLATE_OPTIONS: --concurrency=1
```

### Weblate 啟動

設定檔完成後可以在 weblate 資料夾建立與啟動。

```bash
docker compose up –build
```

第一次執行需要等待些許時間初始化。

## 建立翻譯設定檔

### 來源

<b style="font-weight:normal;" id="docs-internal-guid-d583407c-7fff-a904-57d1-ebf377162ed7"><div dir="ltr" style="margin-left:0pt;" align="left">
來源 | https://github.com/bitwarden/clients
-- | --
分支(branch) | master
提交(commit) | cdb01ce8f70bfb7f1144ce0fcf89228027e06fde
版本 | 2023.12.0
日期 | 2023/12/05

</div></b>

### Weblate 翻譯元件

browser
<b style="font-weight:normal;" id="docs-internal-guid-da578342-7fff-3bab-1719-b00b2bbcacf2"><div dir="ltr" style="margin-left:0pt;" align="left">
組件名稱 | clients-browser
-- | --
檔案格式 | WebExtension JSON 檔
檔案遮罩 | apps/browser/src/_locales/*/messages.json
單語言的基底語言檔 | apps/browser/src/_locales/en/messages.json
語言篩選 | ^(zh_TW)$
</div></b>

browser store
<b style="font-weight:normal;" id="docs-internal-guid-c2edbe9d-7fff-8887-a339-f1e62db3e376"><div dir="ltr" style="margin-left:0pt;" align="left">
組件名稱 | clients-browser-store
-- | --
檔案格式 | .NET 資源檔
檔案遮罩 | apps/browser/store/locales/*/copy.resx
單語言的基底語言檔 | apps/browser/store/locales/en/copy.resx
語言篩選 | ^(zh_TW)$
</div></b>

desktop
<b style="font-weight:normal;" id="docs-internal-guid-473f1483-7fff-b63a-02b4-d9d17b9631c3"><div dir="ltr" style="margin-left:0pt;" align="left">
組件名稱 | clients-desktop
-- | --
檔案格式 | WebExtension JSON 檔
檔案遮罩 | apps/desktop/src/locales/*/messages.json
單語言的基底語言檔 | apps/desktop/src/locales/en/messages.json
語言篩選 | ^(zh_TW)$
</div></b>

web
<b style="font-weight:normal;" id="docs-internal-guid-9c052481-7fff-cdb5-c30b-3e578fe24ab4"><div dir="ltr" style="margin-left:0pt;" align="left">
組件名稱 | clients-web
-- | --
檔案格式 | WebExtension JSON 檔
檔案遮罩 | apps/web/src/locales/*/messages.json
單語言的基底語言檔 | apps/web/src/locales/en/messages.json
語言篩選 | ^(zh_TW)$
</div></b>


### 建立Demo測試
環境：Ubuntu 22.04
工具：NodeJS v18、NPM v9
```
curl -sL https://deb.nodesource.com/setup_18.x | sudo -E bash -

sudo apt-get install -y nodejs
```

下載專案
```
git clone https://github.com/bitwarden/clients.git
```

進入專案
```
cd ~/clients
```

安裝相依套件(乾淨安裝)
```
npm ci
```

### web

進入web
```
cd ~/clients/apps/web
```

建構並監控
```
npm run build:bit:watch
```

### browser

進入browser
```
cd ~/clients/apps/browser
```

建構
```
npm run build
```
ps. 可使用「npm run build:watch」，監控文件的變更，並在檢測到更改時自動重新執行建構過程

使用
```
建構完畢後，預測會產生build資料夾在當下目錄。
~/clients/apps/browser/build
使用有支援擴充功能的瀏覽器，這邊舉例Google Chrome，來載入並查看。
1.進入擴充功能管理「chrome://extensions/」
2.啟用「開發人員模式」
3.載入未封裝項目
4.開啟「~/clients/apps/browser/build」資料夾
ps.如果有變更，要立即在chrome呈現的話，需要點擊一下「重整按鈕」，才會有你新建構的內容。
```

### desktop
額外工具：
build-essential
libsecret-1-dev
libglib2.0-dev
Rust
```
sudo apt update
sudo apt install build-essential libsecret-1-dev libglib2.0-dev

curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs | sh
```

進入desktop/desktop_native
```
cd ~/clients/apps/desktop/desktop_native
```

安裝環境
```
rustup target add x86_64-unknown-linux-musl
```

在當前終端機，設置環境變量
```
source "$HOME/.cargo/env"
export PKG_CONFIG_ALL_STATIC=1
export PKG_CONFIG_ALLOW_CROSS=1
```

建構
```
npm run build -- --target x86_64-unknown-linux-musl
```

回到desktop
```
cd ~/clients/apps/desktop/desktop_native
```

運行
```
npm run electron
```