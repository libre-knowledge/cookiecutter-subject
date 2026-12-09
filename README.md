# 《自由知識協作平台》主題 Cookiecutter 範本

快速創建風格一致的《自由知識協作平台》主題

<https://gitlab.com/libre-knowledge/cookiecutter-subject>  
[![GitLab CI 持續整合流程狀態標章](https://gitlab.com/libre-knowledge/cookiecutter-subject/badges/main/pipeline.svg?ignore_skipped=true "點擊查看 GitLab CI 持續整合流程的運行狀態")](https://gitlab.com/libre-knowledge/cookiecutter-subject/-/commits/main) [![「檢查專案中的潛在問題」GitHub Actions 作業流程狀態標章](https://github.com/libre-knowledge/cookiecutter-subject/actions/workflows/check-potential-problems.yml/badge.svg "本專案使用 GitHub Actions 自動化檢查專案中的潛在問題")](https://github.com/libre-knowledge/cookiecutter-subject/actions/workflows/check-potential-problems.yml) [![pre-commit](https://img.shields.io/badge/pre--commit-enabled-brightgreen?logo=pre-commit&logoColor=white "本專案使用 pre-commit 檢查專案中的潛在問題")](https://github.com/pre-commit/pre-commit) [![REUSE 規範遵從狀態標章](https://api.reuse.software/badge/gitlab.com/libre-knowledge/cookiecutter-subject "本專案遵從 REUSE 規範降低軟體授權合規成本")](https://api.reuse.software/info/gitlab.com/libre-knowledge/cookiecutter-subject)

## 使用說明

以下說明本產品的使用方式：

### 先決條件

使用本產品前您需已滿足下列條件：

* 已安裝下列軟體：
    + [Cookiecutter](https://cookiecutter.readthedocs.io)
    + [Git](https://git-scm.com)  
      用於版本控制
    + （選用） [pre-commit](https://pre-commit.com)  
      用於 Git 修訂版提交前的自動化檢查
    + （選用）[reuse](https://codeberg.org/fsfe/reuse-tool)  
      用於檢查專案中的軟體授權合規性
    + （選用）[Project initializer](https://gitlab.com/brlin/project-initializer)  
      用於自動化建立 GitLab 專案與 GitHub 鏡像版控庫
* 您的電腦可連接網際網路

### 使用方式

1. 開啟文字終端機
1. 切換作業目錄至要建立主題的親主題目錄
1. 於要建立主題的親主題目錄執行下列命令自 Cookiecutter 範本建立新主題：

    ```bash
    cookiecutter gl:libre-knowledge/cookiecutter-subject
    ```

   執行上述命令後，輸入下列資訊：

    + 請輸入主題名稱：輸入主題的中文顯示名稱
    + 請輸入主題英文名稱：輸入主題的英文顯示名稱
    + 請輸入主題縮寫：直接使用預設值
    + 請輸入主題描述：輸入主題的簡短描述
1. 切換作業目錄至新主題目錄中
1. 執行下列命令初始化 Git 版控庫：

    ```bash
    git init
    ```

1. （選用）執行下列命令設定 pre-commit：

    ```bash
    pre-commit install
    ```

1. 執行下列命令將當前內容移進 Git 版控庫的新修訂版提交準備區域：

    ```bash
    git add .
    ```

1. 執行下列命令將當前內容提交至 Git 版控庫：

    ```bash
    git commit -m 'chore: 初始化新主題' --signoff
    ```

1. （如果有安裝 project-initializer）執行下列命令初始化專案：

    ```bash
    project-initializer
    ```

1. （如果沒有安裝 project-initializer）：
    1. 開啟 Web 瀏覽器
    1. 使用瀏覽器登入 [GitLab](https://gitlab.com/)
    1. 開啟[自由知識協作平台 Libre Knowledge Collaboration Platform · GitLab](https://gitlab.com/libre-knowledge)頁面
    1. 點擊右側的「Create project」按鈕開啟[New project · GitLab](https://gitlab.com/projects/new?namespace_id=13762010)頁面
    1. 點擊「Create blank project」按鈕建立新專案：
        - Project name: 輸入「_主題名稱_ _主題英文名稱（如果有）_」（如果撞到 GitLab 的字元限制請斟酌修改）
        - Project slug：輸入 `cookiecutter` 命令「請輸入主題縮寫」步驟所生成的主題識別名稱
        - Project deployment target: 選擇 `Registry (package or container)`
        - Visibility Level: 選擇 `Public`
        - Project Configuration:
            * Initialize repository with a README: 取消勾選
    1. 點擊下方的「Create project」按鈕完成專案建立
    1. 展開左側欄的「Settings」分類，然後點擊「General」選項進到專案的通用設定頁面
    1. 於「Project description」欄位輸入 `cookiecutter` 命令「請輸入主題描述」步驟所生成的主題描述文字
    1. 點擊下方的「Save changes」按鈕儲存專案描述設定
    1. 登入 [GitHub](https://github.com/)
    1. 開啟[自由知識協作平台（鏡像用） Libre Knowledge Collaboration Platform(Mirrored)](https://github.com/libre-knowledge)頁面
    1. 點擊右側的「New」按鈕開啟 [New repository](https://github.com/organizations/libre-knowledge/repositories/new) 頁面，輸入下列欄位：
        - Repository name: 輸入 `cookiecutter` 命令所生成的主題識別名稱
        - Description: 輸入 `cookiecutter` 命令「請輸入主題描述」步驟所輸入的主題描述文字
        - Choose visibility: 選擇 `Public`
    1. 點擊下方的「Create repository」綠色按鈕建立新的版控庫
    1. 點擊右側的「Code」綠色按鈕複製 GitHub 鏡像版控庫的 HTTPS 協議地址
    1. 回到 GitLab 專案頁面，展開左側欄的「Settings」分類，然後點擊「Repository」選項進到專案的儲存庫設定頁面
    1. 在「Mirroring repositories」區塊，點擊右上角的「Add new」按鈕新增新的版控庫鏡像設定：
        - Git repository URL: 將剛剛複製的 GitHub 鏡像版控庫的 HTTPS 協議地址貼上
        - Username: 輸入 GitHub 帳號的識別名稱
        - Password: 輸入推送鏡像版控庫用之 GitHub 個人存取用身分驗證象徵物(Personal Access Token)
    1. 點擊下方的「Mirror repository」按鈕完成鏡像設定

---

本主題為[自由知識協作平台](https://gitlab.com/libre-knowledge/libre-knowledge)的一部分，除部份特別標註之經合理使用(fair use)原則使用的內容外允許公眾於 [4.0 國際版（或其更近期版本之）Creative Commons 姓名標示-相同方式分享 授權條款](https://creativecommons.org/licenses/by-sa/4.0/) 授權範圍內自由使用

如有任何問題，歡迎於本主題的[議題追蹤系統](https://gitlab.com/libre-knowledge/{{ cookiecutter.subject_slug }}/-/issues)創建新議題反饋
