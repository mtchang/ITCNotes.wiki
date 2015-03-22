= Welcome =
* 此份文件所在網址：http://jangmt.com/ --> 講義筆記 --> CentOS6 課程
* 直接網址：http://jangmt.com/wiki/index.php/CentOS_outline

* 張明泰 [[user:mtchang]]
*# email/google talk/google plus: mtchang.tw.AT.gmail.com
*# http://www.facebook.com/jangmt (歡迎加我)

* 個人網站及線上講義網址：http://jangmt.com/
* 教材使用的 OS source http://ftp.twaren.net/Linux/CentOS/6/ (6版最新版64bit版本講義用)[http://ftp.twaren.net/Linux/CentOS/6/isos/x86_64/ 光碟影像檔下載])


= 影音 =

* 影片連結：
:# Welcome -- 待補...
:# 課程章節 -- 待補...
:# 關於Linux的介紹 -- 待補...
:# 課程的環境 -- http://youtu.be/SxSy5XrvsNQ

== 教學及學習方式 ==
* 在這個課程可以學到的。
*# 作業系統概念
*# Linux基本操作
*# Linux伺服器
*# 資訊人員的經驗分享

* 培養自我解決問題的能力。
*# 資訊能力的基本功
*# 邏輯及思考
*# 熱情及興趣

* 上課前：
*# 自行閱讀教材，完成上課前需要準備的實作項目。
*# 和同學討論並試做作業，但不需要分享答案。

* 上課時：
*# 老師補充線上教材的不足及複習
*# Q&A
*# 習題講解(由同學來說明習題的作法)

* 上課後：
*# 每次上完課後把作業完成上傳於討論區內的作業主旨下回文。
*# 每個段落完成後將學習過程記錄及心得分享，於自己的網誌上。([http://www.blogger.com blogger 是個很棒的BSP])

== 書籍 ==
* 鳥哥的 Linux 私房菜館 http://linux.vbird.org/

= About This Class =
* 時間安排 
* SA1 24HR
* SA2 24HR
* SA3 42HR

== 課程章節 ==
* sa1-introductionSA I (RH124)介紹
# sa1-unit1Gnome 圖型化桌面環境
# sa1-unit2使用 Nautilus 管理檔案
# sa1-unit3圖型介面中的 HLEP
# sa1-unit4設定本地端服務
# sa1-unit5管理實體儲存裝置(Physical Storage I)
# sa1-unit6管理邏輯卷側(Logical Volumes)
# sa1-unit7監看系統資源
# sa1-unit8管理系統軟體
# sa1-unit9啟動 BASH 
# sa1-unit10文字環境的HELP
# sa1-unit11基礎網路連線
# sa1-unit12管理使用者和群組
# sa1-unit13從命令列管理檔案
# sa1-unit14Linux檔案存取權限
# sa1-unit15管理遠端系統
# sa1-unit16設定遠端服務
# sa1-unit17管理實體儲存裝置(Physical Storage II)
# sa1-unit18安裝 Linux 圖型介面
# sa1-unit19管理虛擬機器
# sa1-unit20控制開機程序
# sa1-unit21部署檔案分享服務
# sa1-unit22安全的網路服務
# sa1-unit23全面複習

* SA2(RH134)
# sa2-introductionSA II介紹
# sa2-unit1自動安裝 CentOS Linux
# sa2-unit2存取命令列模式
# sa2-unit3中間的命令列工具
# sa2-unit4正規表示式、管線及輸出入轉向
# sa2-unit5網路設定和問題排除
# sa2-unit6管理簡單的分割區和檔案系統
# sa2-unit7使用 LVM 管理固定儲存
# sa2-unit8存取網路分享服務：NFS 和 CIFS
# sa2-unit9管理使用者帳號
# sa2-unit10LDAP網路使用者帳號
# sa2-unit11控制檔案存取(ACL)
# sa2-unit12管理SELINUX
# sa2-unit13安裝管理軟體
# sa2-unit14管理安裝服務
# sa2-unit15分析儲存記錄
# sa2-unit16管理程序
# sa2-unit17調整維護核心
# sa2-unit18系統救援技術

* SA3 (RH254)
# sa3-introductionSA III介紹
# sa3-unit1課堂環境介紹
# sa3-unit2使用者安全
# sa3-unit3基本 bash 命令稿與工具
# sa3-unit4檔案安全與GnuPG
# sa3-unit5套件管理
# sa3-unit6網路監看
# sa3-unit7進階網路設定
# sa3-unit8安全的網路傳輸
# sa3-unit9網路校時服務
# sa3-unit10系統監看與記錄檔
# sa3-unit11安全儲存
# sa3-unit12SSL加密的網頁服務
# sa3-unit13網頁服務額外設定
# sa3-unit14基礎SMTP設定
# sa3-unit15DNS服務
# sa3-unit16NFS檔案分享
# sa3-unit17CIFS檔案分享
# sa3-unit18FTP檔案分享
# sa3-unit19開機過程問題處理

= 關於 Linux 的介紹 =
== 什麼是 Linux ==
* Linux 是一套作業系統，用來管理電腦的資源，並作為人類和電腦間的橋樑。
* Linux 、 MAC OS 和 Windows 的都是作業系統，差別只在於相關的應用軟體及部份的硬體架構的不同。
* GNU/Linux 是一套自由且免費的作業系統，你只需要花費媒體及運輸成本即可取得，無須為此作業系統而花費金錢購買授權。(某些商業版本因為LOGO及資訊軟體服務，需要花費費用)，他在十幾年前就以資訊服務為其商業模式。

== Linux 可以做什麼事？ ==
* Linux 可以取代 Windows 嗎？
# 很常被問題到的一個問題：我無法回答，得看您對於 XX 依賴有多深而定，如果您願意改變一下使用習慣，或許有可能取代。
* 可以替用的相對產品？
# 你會使用 Office嗎？ [http://zh.openoffice.org/ Openoffice],abword , [http://zh-tw.libreoffice.org/ LibreOffice]
# 流程圖？http://projects.gnome.org/dia/ DIA]
# 上網？[http://moztw.org/ FireFox],[http://www.opera.com/ opera],[http://www.google.com/chrome Google Chrome]
# 收發Email？[http://www.moztw.org/thunderbird/ ThunderBird]
# ftp 抓檔？[http://filezilla-project.org/ filezilla]
# 上BBS？ [http://code.google.com/p/pcmanx-gtk2/ pcman]、支援ANSI及big5的終端機
# 抓檔？ P2P[http://www.emule-project.net/ emule驢子]、[http://azureus.sourceforge.net/ azureus毒蛙]
# 即時通訊？[http://www.pidgin.im/ Pidgin],Kpote
# 寫網頁？[http://www.kompozer.net/ kompozer]
# 美工繪圖？[http://www.gimp.org/ GIMP]
# 機械、建築製圖？[http://www.qcad.org/ QCAD],[http://projects.gnome.org/dia/ DIA]
# 輸入法？[http://chewing.csie.net/ 新酷音輸入法]
# 寫程式？[http://www.eclipse.org/ eclipse], [http://aptana.com/ aptana]
# 3D繪圖？[http://www.blender.org/ blender], [http://www.tech-edv.co.at/lunix/CADlinks.html more]...
# 遊戲 [http://www.dosbox.com/ DOSBOX] 可以玩很多DOS老遊戲,[http://mamedev.org/ MAME]模擬器，可以玩很多大型電玩遊戲

* Linux目前實務上不能做的事或不好做到的功能？
*# 打 Windows 上的原生電玩....例如魔獸、跑跑卡丁車.....(用wine可以模擬達成)
*# 使用IC讀卡機存取網路ATM或網路報繳稅(因為大多數網頁只支援 IE 的讀卡元件)
*## [http://netbank.esunbank.com.tw/webatm/Q&A_016.htm?ctype=b&cid=hotserviceLinux_ebanking_990104_991231&oid=webatmst_03 玉山銀行webatm可以用Linux]
*## 中國信託不用讀卡機，可以支援Linux登入管理個人銀行。
*# 類似AuotCAD的製圖寫中文 ....(QCAD軟體限制..寫英文沒問題)

== Linux簡介 ==
<!-- 顯示圖片在左邊 -->
[[File:Unix_history-simple.en.svg|thumb|200px|UNIX的歷史演進圖表]]
[[File:Unix-history.svg|thumb|200px|UNIX的歷史演進圖表]]
* 1969年以前：一個偉大的夢想--Bell,MIT與GE的『Multics』系統
* 1969年：[http://golangd.com/viewtopic.php?f=5&t=20 Ken Thompson]用 Assembler 寫出一個小型file server system,只是為了玩一套名為『太空旅遊』的遊戲
* 1973年：Unix的正式誕生，Ritchie等人以C語言寫出第一個正式Unix核心
* 1977年：Unix分支--BSD的誕生
* 1979年：System V 架構與版權宣告
* 1983年，Richard Stallman 創立了[http://zh.wikipedia.org/w/index.php?title=GNU%E8%A8%88%E5%8A%83&variant=zh-tw GNU計劃]（[http://zh.wikipedia.org/w/index.php?title=GNU&variant=zh-tw GNU Project]）
*# 《GNU宣言》-重現當年軟體界合作互助的團結精神
*# 為保證 GNU 軟體可以自由地「使用、複製、修改和發佈」，所有 GNU 軟體都包含一份在禁止其他人添加任何限制的情況下, 授權所有權利給任何人的協議條款，GNU通用公共許可證（GNU General Public License，GPL）。這個就是被稱為「反版權」（或稱 Copyleft）的概念。
<pre>
* 取得軟體與原始碼
* 可以自由的複製該軟體；
* 可以將取得的原始碼進行程式修改工作，使之適合你的工作
* 可以將你修改過的程式，再度的發行
* 應該將你修改過的程式碼回饋於社群
</pre>
* 1984年之一：x86 架構的 Minix 作業系統誕生,純粹用於教學用途。
* 1988年：圖形介面XFree86計畫
* 1991年 Linux 內核發布的時候，GNU計畫已經幾乎完成了除了系統內核之外的各種必備軟體的開發。
* 1991年10月（Linus Torvalds）在comp.os.minix上發佈一則訊息[http://groups.google.com/group/comp.os.minix/msg/b813d52cbc5a044b 原文連結]
* UNIX的歷史演進圖表([http://zh.wikipedia.org/zh-tw/Unix 引用外部圖檔])
[[File:Unix.png|UNIX的歷史演進圖表]]
* [http://people.ofset.org/~ckhung/a/c_83.php 從革奴大眾公有版權 (GPL) 看資訊產業的未來--洪朝貴老師]
* [http://blog.jangmt.com/2009/12/3-unix-like.html 原碼3路 ﹣開放源碼的歷史(動畫版)]

==  Linux的套件(Linux distributions) ==
* Kernel(核心) + Softwares(軟體) + Tools(管理工具) = distributions(套件)
# Kernel http://www.kernel.org 核心用途用來作為作業系統及管理工具和電腦硬體間溝通的介面
# Tools 管理工具，用來管理作業系統
# Software 軟體，Linux上的應用程式

* 遵循的套件標準：
# Linux Standard Base (LSB)規範開發者http://www.linuxbase.org/ 
# File system Hierarchy Standard (FHS) 規範目錄 http://www.pathname.com/fhs/ 
* Linux的套件版本繁多，所以有了觀察套件發展的網站 distrowatch.com [http://distrowatch.com/ 套件統計排名網站]

* 較流行的 Linux distributions官方網站 
# [http://www.debian.org Debain] Debian，是一種自由作業系統，全稱Debian GNU/Linux，採用Linux作為核心，由Debian計畫（Debian Project）組織維護。Debian是一個純粹由自由軟體所組合而成的作業環境，而其背後並沒有任何的營利組織支持，它的開發團隊全部都是來自世界各地的志願者，官方開發者的總數就將近1000名，而非官方的開發者亦為數眾多。[http://zh.wikipedia.org/w/index.php?title=Debian&variant=zh-tw ref]
# [http://www.ubuntu.com Ubuntn] 是一個以桌面應用為主的Linux作業系統，其名稱來自非洲南部祖魯語或豪薩語的「ubuntu」一詞，意思是「人道待人」。Ubuntu建基於Debian發行版和GNOME桌面環境，而與Debian的不同之處在於，其每6個月發佈一次，且每次發佈的版本均提供為期18個月的支援。[http://zh.wikipedia.org/w/index.php?title=Ubuntu&variant=zh-tw ref]
# [http://www.novell.com/linux/ SUSE] SUSE Linux原是以Slackware Linux為基礎，並提供完整德文使用介面的產品。2003年11月4日，Novell收購的SUSE。 Novell也向大家保證SUSE的開發工作仍會繼續下去。詳細：http://zh.wikipedia.org/zh-tw/SUSE_Linux
# [http://www.opensuse.org OpenSuSE]  OpenSUSE 是一個開放社群的計劃，由Novell贊助，以開發及維護一般日常使用的Linux為目的，而其前身為 SUSE Linux。[http://zh.wikipedia.org/w/index.php?title=Opensuse&variant=zh-tw ref]
# [http://fedora.redhat.com Fedora ] 由 Fedora Porject 社群開發、Red Hat 公司贊助，目標是建立一套新穎、多功能（桌面與伺服器等[來源請求]）並且自由（開放原始碼）的作業系統。[http://zh.wikipedia.org/wiki/Fedora_Core ref]
# [http://www.redhat.com RedHat] Red Hat Linux是商業上運作最成功的一個Linux發行套件，普及程度很高，由Red Hat 公司發行。[http://zh.wikipedia.org/w/index.php?title=Redhat&variant=zh-tw ref]

== 如何選擇所需要的Linux版本 ==
* 可以參考這裡 [http://zh.wikipedia.org/w/index.php?title=Linux%E5%A5%97%E4%BB%B6%E5%88%97%E8%A1%A8&variant=zh-tw Linux套件列表]-表列各套件特色
* 個人建議
# 初學Linux者：Fedora 或 Ubuntu 免費、書籍文件資源多。
# 想考認證的使用者或是企業用戶：SUSE Linux、RedHat(RHEL)、CentOS
# 玩家：Debian，軟體多社群大、彈性大
# 沒有絕對的標準，端看使用者本身的需要及習慣。

== Linux哪裡下載 ==
* 各套件官方網站
* [http://ftp.twaren.net/ 國網中心 FTP]
* [ftp://ftp.nsysu.edu.tw/ 中山大學 FTP]

== 自由軟體常見授權模式 ==
* Open Source
*# GNU General Public License 要分享
*# Berkeley Software Distribution (BSD) 自由的用
* 權力不變，創意無限(CC授權)
* http://creativecommons.org.tw/
* BSD,Apache,GPL,LGPL,MIT - 比較整理：
* http://www.awflasher.com/blog/archives/939

* 案例(1):[http://www.openfoundry.org/component/option,com_content/Itemid,331/id,504/task,view/ 全球第一個 GPL 完整法院訴訟案例剖析-Dlink]

* 案例(2): CISCO Linksys案例：
# [http://www.zdnet.com.tw/members/1000103060/blog/?v=post&id=10000233 CISCO Linksys 違反 GPL - Linksys使用了Linux 2.4.5核心系統與其他的GPL程式碼]
# 詳細說明 http://zh.wikipedia.org/zh-tw/Linksys
# 延伸閱讀 但是造成了 NSLU 計畫及 LinkSYS的熱銷 http://www.nslu2-linux.org/
# 延伸閱讀 ASUS WL-500G 也是類似的狀況造成了 oleg 及 TOMATO 等其他韌體版本的出現 http://oleg.wl500g.info/ 有了好用又穩定的韌體。  

* 案例(3):[http://www.openfoundry.org/component/option,com_content/Itemid,345/id,2212/task,view/ 承認 Windows 7 工具程式包含 GPL 程式碼 微軟將公開原始程式 ]- 可以幫助 netbook 使用者，在沒有 DVD 磁碟機的情況下，安裝 Windows 7 的工具
# [http://wudt.codeplex.com/ Windows 7 USB/DVD Download Tool (WUDT)] - 微軟已不提供下載

* 案例(4):Google Android OS 的問題？
# [http://freesf.tw/modules/news/article.php?storyid=3800 Linux Kernel的維護者 Greg Kroah-Hartman宣佈，將Android 代碼從Linux kernel 代碼庫中刪除]
# 評論關於這件事件 http://nckuhuahua.pixnet.net/blog/post/30617597
# 評論 http://www.cnbeta.com/articles/103737.htm
* 社群的 COSCUP http://coscup.org/ 每年8月份年會

== 體驗你的Linux ==
* 主機 Domain name : linux.jangmt.com
*# 帳號:(上課會公佈)
*# 密碼:(上課會公佈)
* 登入方式 ssh , ftp , http
* ssh 使用 putty or [http://ntu.csie.org/~piaip/pietty/ pietty] or [http://www.netsarang.com/products/xsh_overview.html xshell] (請自行 http://google.com )
* ftp 使用 winscp or filezilla 

* 終端機模式常用指令與輔助：
*# 命令(command) --help 查看輔助說明
*# ls  (列出目錄內容)
*# who (查看線上有誰)
*# last  (曾經登入系統的使用者紀錄)
*# logout (登出系統)
*# cd [path] (切換目錄)
*# ifconfig (看目前主機IP)
*# host  (Domain查詢目前的名稱及IP對應)
*# ping 主機ip or 網域名 (測試遠端主機是否連線)
*# Ctrl + C (shell輔助鍵中斷)
*# Ctrl + Z (shell輔助鍵暫停)
*# Ctrl + D (shell輔助鍵輸入中斷)
*# mutt  (信件軟體,文字化圖形介面)
*# mail  (信件軟體,簡單版)
*# ftp   (ftp上下傳文字工具)
*# wget  (抓url的工具程式)

== 認證考試 ==
* 目前常見的 Linux 認證
# [http://www.lpi.org/en/lpic.html LPIC level 1、LPIC level 2]-Linux Professional Institute，是一個非營利組識，目的在提供在Linux社群中一個中立，不受散佈套件及地區限制，關於使用者能力及實際工作的證明。這個證明就稱為LPIC。LPIC所有測驗均採用選擇題，一旦認證通過， LPIC是永久有效的。(2006.1月修正不再永就有效)
# [http://www.novell.com/training/certinfo/clp/ NCLP]-由Novell在主推的SUSE Linux的認證考試，考試過程全部都實作，電腦閱卷當場計分，時間約為3hr(會有地域性的不同)。
# [https://www.redhat.com/training/rhce/courses/ RHCE/RHCSA]-RedHat公司的RHCE認證考試，特色是考試過程全部都實作，電腦閱卷。
* LPI模擬測驗 http://www.linux-praxis.de/lpisim/lpi101sim/index.html
* [http://forum.icst.org.tw/phpbb/viewtopic.php?f=43&t=8207 證照的反思與迷思] - 證照考試只是一個過程，至少證明你達到一定的能力水準。

= 課程的環境 =

== 關於 RHEL ==
* 以企業為目標的作業系統
* 專注於成熟的開放原始碼技術
* 18-24 月的生命週期
* 領導認證OEM和ISV(ISV 獨立軟體開發夥伴)產品 
* 兩種不同的分類(Server、Client)
* 一年的訂購支援
* 每個版本釋出後7年的支援，每天24hr每週7天的支援
* 官方介紹 http://www.redhat.com/red_hat_network/
* 支援19種語言

== Fedora ==
* Fedora http://fedoraproject.org/
* Fedora Linux （第七版以前為Fedora Core）是較具知名度的Linux發行套件之一，由Fedora Project社群開發、紅帽公司贊助，目標是建立一套新穎多功能並且自由的作業系統。
* Fedora 是基於 Red Hat Linux 的延伸計畫，在 Red Hat Linux 終止發行後紅帽公司計畫以 Fedora 來取代 Red Hat Linux 在個人應用的領域
* 另外發行的Red Hat Enterprise Linux（Red Hat企業版Linux，RHEL）則取代Red Hat Linux在商業應用的領域。
* Fedora的功能對於使用者而言，它是一套功能完備、更新快速的免費作業系統。
* 對贊助者Red Hat公司而言，它是許多新技術的測試平台，被認為可用的技術最終會加入到Red Hat Enterprise Linux中。
* Fedora Project大約每六個月發佈新版本，目前 Fedora 最新的版本是Fedora 18。
* RedHat不保證支援
* 參考資料：http://zh.wikipedia.org/zh-tw/Fedora

== CentOS ==
* Community ENTerprise Operating System是Linux發行版之一，它是來自於Redhat Enterprise Linux依照開放原始碼規定釋出的原始碼所編譯而成。
* 兩者的不同，在於CentOS並不包含非開放原始碼軟體。
* 2013.1.7 [http://www.redhat.com/about/news/press-archive/2014/1/red-hat-and-centos-join-forces RedHat 宣布和 Centos 社群合作加速創新的發展]。
* 參考資料：http://zh.wikipedia.org/wiki/CentOS
* centos wiki: http://wiki.centos.org/FrontPage

== 硬體環境 ==
* 可以上網的電腦當成基本的工作平台，記憶體最少需要 2GB 以上。
* 上課用的作業系統以 VirtualBOX 模擬出來的 Linux 為主要的練習機器。
* 作業系統 Linux 、 MAC OS、windows 都可以，只要能夠安裝 VirtualBox 軟體。
* 虛擬機器的網路需依據狀況設定橋接 PC 網路或是 NAT PC 網路。

== 軟體環境 ==
* [http://wiki.centos.org/Download CentOS最新版] 或RHEL最新版本的安裝光碟。可以到 CentOS 官方網站或是台灣的 mirror site 下載 http://ftp.twaren.net/Linux/CentOS/6/isos/x86_64/ 。
:* 這裡以目前主流的 INTEL 64 bit CPU 版本為主說明，再這版本內光碟片分成 LIVEDVD、DVD、miniinstall及 netinstall等版本，差異是安裝使用的方式。
:* 請下載使用 [http://ftp.twaren.net/Linux/CentOS/6/isos/x86_64/ netinstall.iso] 網路安裝光碟來進行本課程的安裝。

* VirtualBOx 虛擬機器或實體的PC一台，已安裝練習的作業系統。
:* VirtualBOX下載：http://www.virtualbox.org/wiki/Downloads

* 安裝的細節說明：請參考 [http://jangmt.com/wiki/index.php?title=Linux_intro2#.E5.AE.89.E8.A3.9D.E7.B7.B4.E7.BF.92.28.E4.BD.BF.E7.94.A8.E8.99.9B.E6.93.AC.E6.A9.9F.E5.99.A8.29 Linux_intro2]的說明安裝

== kickstart 快速安裝方式說明 ==
* 第一次安裝通常因為選擇太多，所以會造成很多的猶豫及困擾。所以為了教學方便，這裡準備了一個自動安裝的方式，讓大家快速的入門。
* 情境描述：這裡使用以 windows 為核心的的作業系統，再上面安裝 VirtualBOX 虛擬機器，這樣可以保證你的windows電腦可以上網，則VirtualBOX就可以上網安裝，於是我可以使用網路安裝光碟配合準備好的 kickstart 設定擋，達到自動快速安裝的目的。
* 請先安裝好 virtualbox 並設定一台機器，設定內容如下圖示所示。
[[File:Centos6study_install_virtualbox.png]]
:* 作業系統及版本 Linux ->''' REDHAT 64bit''' (RedHAT ~~ CentOS)
:* 系統：'''記憶體 768MB''' 、 預設'''光碟開機'''、光碟片放入 [http://ftp.twaren.net/Linux/CentOS/6/isos/x86_64/ netinstall.iso]
:* 顯示：預設值
:* 硬碟設定：'''新增硬碟 VDI格式、80GB容量、動態配置硬碟''' (此硬碟會用多少才佔據多少空間)
:* 網路：預設值，網卡為 Intel PRO/100MT Desktop('''NAT模式''')

* VirtualBOX 開機，底下為 netinstall.iso 開機光碟的畫面
[[File:Centos6study_install_menu.png]]
:* 1.為安裝或升級 Linux
:* 2.系統及基本顯示安裝
:* 3.救援模式
:* 4.本地端開機
:* 5.記憶體測試
:* 這裡全部都不選，'''使用 ESC 按鍵可以進入 boot: 手動輸入模式'''(畫面如下)

* kickstart 網址輸入
[[File:Centos6study_install_boot_kickstart_small.png]]
:* 點選視窗中間游標會進入視窗，VirtualBOX 與 Windows 桌面的切換熱鍵預設是''''右邊的Ctrl'''。
:* 請在 boot: 輸入底下粗體字內容
:* boot: '''linux ks=http://jangmt.com/ks/centos6study.cfg'''
:* 這是說，請開機安裝程式前往 http://jangmt.com/ks/centos6study.cfg 這個網址抓取安裝設定檔案，並且依據設定擋內容自動安裝。

* '''如果你的電腦為 32bit 的 CPU 請使用 http://jangmt.com/ks/centos6studyi386.cfg 這個設定檔，且需要使用 32bit (i386) 的 netinstall.iso 檔案，並建議你該更新電腦了'''。

* 安裝完成，就可以登入使用了，但是有幾點需要注意。
[[File:Centos6study_install_ok2login.png]]
:* 請將 netinstall.iso 從 Virtualbox 光碟機設定中移除，設定硬碟為開機第一順位，才可以從硬碟開機。
:* VirtualBOX 與 Windows 桌面的切換熱鍵預設是'''右邊的Ctrl'''。
:* 帳號：student 密碼：同帳號 (所以請避免在真實網路上使用，有 TCP Wrapper 限制遠端ssh存取)
:* 使用終端機模式時切換 root 請使用 sudo 指令，範例：「sudo su -」

== 安裝 FAQ ==
:* 安裝完成後，出現 「FATAL error ....」的訊息? Q:請將電腦開機設定為'''硬碟第一優先開機'''，並且記得移除光碟片。
:* 安裝過程顯示硬碟空間不足？ Q:硬碟配置請選擇'''動態配置硬碟'''，這樣才不會佔據現有硬碟的空間。安裝完成的影像檔約 3.24GB 大小。
:* 我的電腦不能安裝? Q:請確定你的 CPU 為 64bit 且記憶體在 2GB 以上。

= 習題 =
== 安裝建立一台上課使用的 Linux 虛擬機器 ==
* 請建立一台 VirtualBox 的虛擬機器，規格如下：
# 作業系統及版本 Linux -> REDHAT 64bit (RedHAT ~~ CentOS)
# 系統：記憶體 768MB 、 預設光碟開機、光碟片放入 netinstall.iso
# 顯示：預設值
# 硬碟設定：新增硬碟 VDI格式、80GB容量、動態配置硬碟 (此硬碟會用多少才佔據多少空間)
# 網路：預設值，網卡為 Intel PRO/100MT Desktop(NAT模式)

* 請使用 kickstart 安裝的方式，設定檔來源為 http://jangmt.com/ks/centos6study.cfg 安裝完成上課使用的 Linux 系統，請開啟終端機並輸入下列指令，將你的系統環境告訴我。
# 請使用 student 帳號登入系統，開啟終端機視窗輸入底下的指令。
# sudo su -  (切換為root)
# fdisk /dev/hda -l   (說明：硬碟可能為 /dev/sda or /dev/hdb 如有不同請自行確認)
# df -lh     (磁碟狀況)
# ifconfig   (網卡狀況)
# traceroute 8.8.8.8   (對外連線,虛擬ip會看不到過程)
# cat /root/anaconda-ks.cfg   (安裝過程)
# ping 140.117.11.1   (ctrl+c 中斷ping)  (線路速度及反應)
# date   (目前時間)

* 請將上述的輸出結果，貼到討論區對應的標籤上。

== 安裝建立一台符合要求的 Linux 機器 ==
* 請建立一台 VirtualBox 的虛擬機器，規格如下：
# 作業系統及版本 Linux -> REDHAT 64bit (RedHAT ~~ CentOS)
# 系統：記憶體 768MB 、 預設光碟開機、光碟片放入 netinstall.iso
# 顯示：預設值
# 硬碟設定：新增硬碟 VDI格式、80GB容量、動態配置硬碟 (此硬碟會用多少才佔據多少空間)
# 網路：預設值，網卡為 Intel PRO/100MT Desktop(NAT模式)

* 請下載最新版的 CentOS Linux 6 並使用網路安裝([http://ftp.twaren.net/Linux/CentOS/6/isos/x86_64/ netinstall])的方式安裝 Linux 。
* 安裝來源請自行尋找對應的下載網址。(ex: http://ftp.twaren.net/Linux/CentOS/6/isos/x86_64/)
* 請依下列的需求，安裝好一台 Linux 系統
# 使用 DHCP 設定網路卡 eth0
# 安裝 bootloader 在 MBR
# 設定 root 密碼為 centos
# 時區設定為 Asia/Taipei 時間設定為 UTC
* 分割區配置
{| border="1" style="border-collapse;"
!Partition
!Size
!說明
|-
||/boot
||200MB
||
|-
||/
||512MB
||
|-
||/usr
||8192MB
||
|-
||/home
||200MB
||
|-
||/var
||512MB
||
|-
||swap
||記憶體的1.5~2倍(可以應硬實際狀況調整)
||
|}
* 硬碟空間分割完成後，剩餘分空間保留可以再被切割
* SELinux must be running in the Enforcing mode.
* firewall 必須要關閉
* 軟體安裝請不要全部安裝因為容量不是很大，只需安裝基本的 X 系統及基本的功能即可。
* 在P4等級以上機器跑虛擬機器，此練習一般只需要 20 分鐘的時間，請最多於 40 分鐘內完成。
* 安裝完成後，請依序執行下列指令以供驗證。

# 請使用 root 帳號登入系統，開啟終端機視窗輸入底下的指令。
# sudo su -  (切換為root)
# fdisk /dev/hda -l   (說明：硬碟可能為 /dev/sda or /dev/hdb 如有不同請自行確認)
# df -lh     (磁碟狀況)
# ifconfig   (網卡狀況)
# traceroute 8.8.8.8   (對外連線,虛擬ip會看不到過程)
# cat /root/anaconda-ks.cfg   (安裝過程)
# ping 140.117.11.1   (ctrl+c 中斷ping)  (線路速度及反應)
# date   (目前時間)

* 請將上述的輸出結果，貼到討論區對應的標籤上。

