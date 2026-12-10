# JJClab_HW15
參考筆記: https://github.com/wsunccake/sle15_notes/blob/master/content/ch4.md

--------------------------------------

# 成果概覽表

### 實驗環境

| 項目 | Server | Client |
|---|---|---|
| 作業系統 | SLES 15 | SLES 15 |
| Hostname | sle15-b | sle15-a |
| Server IP | 192.168.146.100 | 192.168.146.129/24 |
| 網路介面 | eth0 | eth0 |

### 練習 8. Apache

| 項目 | 設定與成果 |
| --- | --- |
| 服務用途 | HTTP Web Server |
| 主要套件 | apache2 |
| YaST 模組 | yast http-server |
| systemd Unit | apache2.service |
| 服務狀態 | active |
| 開機自動啟動 | enabled |
| 通訊協定 | TCP |
| 防火牆放行 Port | 80 |
| 防火牆設定方式 | Rich Rule |
| 允許來源 | 192.168.146.0/24 |
| Client 驗證指令 | curl http://192.168.146.100/ |

### 練習 11. TFTP

| 項目 | 設定與成果 |
| --- | --- |
| 服務用途 | 簡易檔案傳輸、PXE 開機 |
| 主要套件 | tftp |
| YaST 模組 | yast tftp-server |
| systemd Unit | tftp.socket、tftp.service |
| 啟動方式 | Socket Activation |
| Socket 開機自動啟動 | enabled |
| 通訊協定 | UDP |
| 初始請求 Port | 69 |
| TFTP 根目錄 | /srv/tftpboot |
| 執行使用者 | tftp |
| Server 防火牆設定方式 | Rich Rule |
| Server 允許來源 | 192.168.146.0/24 |
| Connection Tracking Helper | nf_conntrack_tftp |
| Client 驗證指令 | tftp 192.168.146.100 -c get hostname |
| 下載檔案 | hostname（8 bytes） |
| 下載內容 | sle15-b |

### 練習 10. TELNET：遠端登入伺服器

| 項目 | 設定與成果 |
|---|---|
| 服務用途 | 明文遠端終端連線 |
| Server 套件 | `telnet-server` |
| Client 套件 | `telnet` |
| 套件版本 | 1.2-150000.3.6.1 |
| systemd Unit | `telnet.socket`、`telnet@.service` |
| 啟動方式 | Socket Activation |
| 通訊協定 | TCP |
| Port | 23 |
| Client 驗證指令 | `telnet 192.168.146.100` |
| 最終服務狀態 | inactive |
| 開機自動啟動 | disabled |

## 練習 12. MUNGE

| 項目 | 設定與成果 |
|---|---|
| 服務用途 | HPC 叢集節點間的身分認證 |
| Server | sle15-b（192.168.146.100） |
| Client | sle15-a（192.168.146.129） |
| systemd Unit | munge.service |
| 雙機服務狀態 | active / enabled |
| 共享金鑰路徑 | /etc/munge/munge.key |
| 金鑰大小 | 1024 bytes |
| 金鑰擁有者 | munge:munge |
| 金鑰權限 | 400 |
| SHA256 金鑰比對 | 完全一致 |
| Unix Socket | /run/munge/munge.socket.2 |
| Chrony 時間同步 | 正常 |
| 雙機本機認證 | Success (0) |
| Server → Client 認證 | Success (0) |
| Client → Server 認證 | Success (0) |

--------------------------------------

# 練習 8. Apache：Web Client／Server 架設

## 安裝套件並以YaST開啟HTTP Server

<img width="787" height="87" alt="image" src="https://github.com/user-attachments/assets/9d0451ea-c7b7-44b3-bbbf-5a6f7e3b61dc" />

## Open Port in Firewall 先不勾選，稍後用限制來源網段的防火牆規則進行設定。

<img width="790" height="705" alt="image" src="https://github.com/user-attachments/assets/8b2a8baa-1001-43b6-a4f0-9eb96984f417" />
<img width="791" height="701" alt="image" src="https://github.com/user-attachments/assets/0c427657-c84f-4b7b-b256-34483c297111" />
<img width="792" height="701" alt="image" src="https://github.com/user-attachments/assets/54054f67-19a1-4b8f-8c8c-b9ff9fa202b1" />
<img width="793" height="183" alt="image" src="https://github.com/user-attachments/assets/53bf5dfe-fab1-4887-bec0-7442c64d3fbd" />

## 建立測試網頁

<img width="786" height="69" alt="image" src="https://github.com/user-attachments/assets/f4e3157f-e580-4eff-bb91-699021353e98" />

## Client 驗證

<img width="741" height="235" alt="image" src="https://github.com/user-attachments/assets/c87b9724-3513-44ac-9e94-07272512f1fa" />

### 以瀏覽器驗證

<img width="956" height="196" alt="image" src="https://github.com/user-attachments/assets/db6b6a89-141d-45fe-9f0a-d93229242278" />

-------------------------------------------------------------

# 練習 11. TFTP：開機檔／組態傳送 Client／Server 架設

## 使用 YaST 設定 TFTP

<img width="788" height="703" alt="image" src="https://github.com/user-attachments/assets/de0e5771-2bf4-49e5-beb5-1a462ed0da2e" />
<img width="789" height="217" alt="image" src="https://github.com/user-attachments/assets/5bef2148-b2f2-4d72-88e0-f822e8d6da53" />

## 建立測試檔案

<img width="791" height="235" alt="image" src="https://github.com/user-attachments/assets/b8c95e62-4d9f-4944-a536-47607f8d4fcb" />

## 設定防火牆

<img width="794" height="142" alt="image" src="https://github.com/user-attachments/assets/711fbb2d-203d-4279-bd0b-28ef85c9c8c1" />

## Client下載測試檔案

<img width="785" height="196" alt="image" src="https://github.com/user-attachments/assets/1272fec3-477a-4fe6-840f-82de39782283" />

-------------------------------------------------------------

# 練習 10. TELNET：對照學習（隔離網）

## 啟動 TELNET Server

<img width="794" height="395" alt="image" src="https://github.com/user-attachments/assets/c2964c41-728c-44bb-a9b9-e32e65462643" />

### 其中，telnet@.service 的 static 並非異常，而是表示該服務由 Socket 觸發，不需要單獨設定開機啟動。

## 設定 Server 防火牆

<img width="794" height="699" alt="image" src="https://github.com/user-attachments/assets/50335515-b1d5-45bc-a42c-5e6cc847f43d" />
<img width="791" height="238" alt="image" src="https://github.com/user-attachments/assets/c3a051d5-3b6b-4f54-a2e9-68b32ff21eb8" />

## Client 安裝 TELNET並驗證

<img width="787" height="249" alt="image" src="https://github.com/user-attachments/assets/28b19654-b6f5-4524-82e6-b690a30b9b13" />

## 停用 TELNET Server

<img width="790" height="700" alt="image" src="https://github.com/user-attachments/assets/23c5531a-f098-4e51-ac84-ea43fc7848a7" />
<img width="790" height="288" alt="image" src="https://github.com/user-attachments/assets/7008d16e-527d-4388-b647-5a91a572f878" />

-------------------------------------------------------------

# 練習 12. MUNGE：叢集信任 Client／Server 架設

## Server 安裝 MUNGE

<img width="789" height="702" alt="image" src="https://github.com/user-attachments/assets/12a127c7-3024-4891-a2d1-a9844e3235a4" />
<img width="793" height="231" alt="image" src="https://github.com/user-attachments/assets/2eb20ff8-c867-489f-beb9-4606388bfc10" />

## 調整金鑰權限後啟動MUNGE

<img width="796" height="80" alt="image" src="https://github.com/user-attachments/assets/7dd6998e-8a4a-4934-93f7-15cb0f51450e" />
<img width="798" height="400" alt="image" src="https://github.com/user-attachments/assets/a2e1249e-f882-4950-94ef-385c7275dffb" />

## Server 本機認證測試

<img width="790" height="304" alt="image" src="https://github.com/user-attachments/assets/2653471e-c286-4496-ae91-d44a29341301" />

## Client 共享金鑰設定

<img width="791" height="213" alt="image" src="https://github.com/user-attachments/assets/326793f4-510b-4f8c-b912-5bab869eae77" />
<img width="780" height="196" alt="image" src="https://github.com/user-attachments/assets/7fe0cbc1-6f06-4e0f-8194-7adb5485b099" />
<img width="795" height="94" alt="image" src="https://github.com/user-attachments/assets/0ba3a726-8556-43ab-8eac-b1481d386b30" />

### 兩台VM金鑰一致

## 啟動 Client MUNGE

<img width="797" height="624" alt="image" src="https://github.com/user-attachments/assets/1605dc30-87e4-489b-98c9-517aa5428421" />

### 跨機認證驗證

<img width="787" height="267" alt="image" src="https://github.com/user-attachments/assets/11917ba1-5182-4b4a-bc94-b1e30f2e2668" />
<img width="790" height="289" alt="image" src="https://github.com/user-attachments/assets/69702452-771e-495f-9a9f-d0143c815143" />


---------------------------------------------------------------

# 概念題整理

| 小題 | 問題 | 作答 |
|---|---|---|
| 8-1-1 | 為何修改設定後要先執行 apachectl configtest？ | 檢查Apache設定檔是否有語法錯誤或無效指令，確認OK後重新載入，避免設定錯誤導致服務無法啟動。 |
| 8-1-2 | apache2-prefork 是什麼？httpd.conf 與 conf.d／vhosts 的關係？ | apache2-prefork是使用多個子行程處理請求的Apache 多行程處理模組（MPM）；httpd.conf是主要設定檔，conf.d存放額外設定，vhosts.d存放虛擬主機設定，透過Include載入。 |
| 8-1-3 | 為何防火牆常要同時考慮 HTTP 80 與 HTTPS 443？ | HTTP 使用 TCP 80，通常不加密；HTTPS使用TCP 443，透過TLS保護傳輸。網站提供哪種服務，就必須放行對應連接埠；若僅使用HTTP，不必開放443。 |
| 11-1-1 | TFTP 與 FTP／SFTP 的安全差異 | TFTP 使用 UDP，無登入驗證及加密；FTP 使用 TCP，支援帳號登入但一般 FTP 仍為明文傳輸；SFTP 使用 SSH，具備加密、身分驗證及完整性保護。 |
| 11-1-2 | 目錄權限與 tftp 使用者不正確時，常見症狀是什麼？ | Client 可能出現 Access violation、Permission denied、File not found 或傳輸失敗；原因包括服務帳號缺乏檔案讀取權限、目錄無法進入，或 TFTP 根目錄設定錯誤。 |
| 11-1-3 | TFTP 在 PXE 鏈裡負責傳送什麼？ | TFTP 傳送 PXE Bootloader、相關設定檔，以及可能需要的 Kernel 與 initrd；DHCP 提供位址與啟動資訊，HTTP／NFS 可提供後續安裝媒體。 |
| 10-1-1 | 說明 Telnet 登入為何危險。 | Telnet 使用明文傳輸，帳號、密碼、操作指令及執行結果均可能被第三方透過封包擷取取得，且缺乏可靠的加密與資料完整性保護。 |
| 10-1-2 | 「能通」為什麼仍不能用在管理面？ | 連線成功僅代表服務具有可用性，不代表具備安全性。Telnet 無法有效防止竊聽、身分冒用與中間人攻擊，因此正式環境應使用 SSH 取代。 |
| 12-1-1 | 為何時間不同步會導致 MUNGE 驗證失敗？ | MUNGE 憑證包含建立時間與有效期限（TTL）。若兩台主機的時間差距過大，接收端可能判定憑證尚未生效或已過期，造成認證失敗。 |
| 12-1-2 | 為什麼金鑰外洩等於認證被攻破？傳輸應走什麼通道、檔案權限應如何？ | 所有節點使用相同共享金鑰。一旦金鑰外洩，攻擊者可能偽造叢集認證憑證。應透過 SSH、SCP 等加密通道傳輸，金鑰擁有者為 munge:munge，權限設定為 400。 |
| 12-1-3 | munge -n \| unmunge 驗證的是哪兩件事？ | 第一，確認本機 munged 能正常產生認證憑證；第二，確認本機能解碼並驗證該憑證，包括完整性、有效期限及身分資訊。此指令尚不能證明跨機金鑰一致。 |
