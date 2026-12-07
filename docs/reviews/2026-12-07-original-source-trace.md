# 2026-12-07 原始 PNG 與提示完整追查

本次針對單一待辦清單中的 60 個原圖缺口逐筆追查：找回相同 SHA-256 的原始 PNG **0 張**，仍缺 **60 張**；658〈櫛風沐雨〉的原生成提示仍未找到。網站 1466 張、v151，現用圖及審核均保持，待重畫 0 筆。

另發現 5 個未列入封存清單的交付 ZIP，實際下載後核對 Git blob SHA-1，檢查全部 47 個 PNG 成員，補存 41 個不同 SHA-256 的歷史候選原圖；其餘 6 張已存在，不重複儲存。這 41 張均不是上述 60 張缺失原圖，且所屬成語已有較新通過版本。保存生產者檢視紀錄及提示，另標明未由本次追查進行獨立視覺審核，不當成通過或重新上線。原圖封存總數由 2277 增至 **2318**。

## 查證範圍

- 全部 75 個現存遠端分支／標籤、526 個可達提交；補齊歷史後逐一列舉 29653 個 Git 物件。
- 查閱 291 版目錄、292 版生成提示，為全部 60 筆找到目前原圖雜湊首次寫入目錄的提交。該時間不是原圖生成時間；658 的目錄雜湊在 11 月 5 日已出現，WebP 在 11 月 6 日提交，兩者都沒有原始 PNG 或其提示。
- 核對原有 78 個完整交付包封存清單及 1153 個不同 PNG 成員雜湊，全部對照現存原檔；另逐包下載上述 5 個未登錄交付包。所有現存可達 ZIP 均有對應清單。
- 實際檢查工作區／可讀取暫存位置共 24378 個不同檔案、2536 個 PNG、9 個封裝檔；直接讀取 7760 個本機 Git blob（3,307,417,947 位元組），以 PNG 簽章及 SHA-256 查找，不只比對檔名。
- 重新核對全部 2277 個既有封存原圖及 9065 份紀錄雜湊。
- GitHub 無 release、無 PR head refs。可取得的 9 個 Pages artifact 逐一核對其原始碼提交樹：PNG 只有 3 個應用程式圖示，沒有成語原始 PNG／交付 ZIP；未重複下載這些網站部署包。

## 提示及後續處理

- 59 筆已有歷史場景提示，其中 26 筆明列相符 PNG 雜湊、33 筆是沒有明列 PNG 雜湊的舊格式，已逐筆區分；不把推測補成原始紀錄。
- 658 未出現在任何受查的歷史提示版本或新增交付 manifest。保持「原提示未找回」，不以新寫提示冒充舊提示。
- 60 張現用圖的審核均通過，沒有因此新增重畫需求。下一個可行來源是當初產圖 session 的檔案、其他未掛載環境或外部備份；找到候選後，須與下表完整 SHA-256 相等才可結案。
- 本次結論是「在可取得來源尚未找到」，不宣稱其他 session／外部備份或已過期 artifact 中必定不存在。重畫只能產生新版本，不能抹去舊版原圖缺口；WebP 轉存 PNG 也不能修復來源。

[完整逐筆追查、候選原圖來源及查證範圍（封存 JSON）](https://github.com/kckuo-ai/chengyu/blob/942a8916b27a99a3e0cbafa9bc65e96ca34bc306/records/source/e3d7a5393ca5855733a72437d90c862bf50a2c9781f6dab6597fb86b6d81d9df.json)。缺口的唯一作業清單仍為 `docs/illustration-worklist.json`，以下是本次查證快照，不另建第二份待辦。

## 60 筆查證快照

全部原圖結果均為「可取得來源未找到」；提示欄「有*」表示舊格式未明列 PNG 雜湊。「首次雜湊紀錄」僅為首次在目錄找到該 SHA-256 的提交。

| 編號 | 成語 | 目標原始 PNG SHA-256 | 提示 | 首次雜湊紀錄（台北日期） |
|---:|---|---|---|---|
| 3 | 一丘之貉 | `195fb0250ef04f78246d3695a302b0775313c84daed2def0803fddb7be713d40` | 有 | [2d11d02b](https://github.com/kckuo-ai/chengyu/commit/2d11d02bf7f3520df3c18ab37321cf2ba4f39c91) 2026-11-14 |
| 24 | 勢如破竹 | `cf8a4d790c16d7c7ea43f7c4bc673b3bd1b2ace785df6c89ede504b37dfa090d` | 有 | [edac4b41](https://github.com/kckuo-ai/chengyu/commit/edac4b411c13204ede3b53a22a6ca347ddc921cd) 2026-11-14 |
| 413 | 難兄難弟 | `51171727f36eebc2363f60f5624500e324825e0cc8f0c184879f4114b67911cc` | 有 | [7d4c035f](https://github.com/kckuo-ai/chengyu/commit/7d4c035f0d016bec52581e814d268a61578774dc) 2026-11-15 |
| 571 | 一刻千金 | `3016e2e4b6f7f1daf6eab05299bbc8ecc6b459cb086a689a98ced5edb9dcfc66` | 有 | [c7de1796](https://github.com/kckuo-ai/chengyu/commit/c7de17964cf70edf872d50a11ffbfedf879b08c5) 2026-11-15 |
| 658 | 櫛風沐雨 | `0dcf5997222e18d6d8994662ae91d1653af80c4d76f309b5d36739f0e00d2bbb` | 缺 | [f26b6ac5](https://github.com/kckuo-ai/chengyu/commit/f26b6ac5035a94677ba83f19aaf3eace5cd8343f) 2026-11-05 |
| 705 | 喧賓奪主 | `1373400541adba4d62861b4dcbb22ce4238ffa85f8dd303cca163378ed0ee0b3` | 有 | [e153eb76](https://github.com/kckuo-ai/chengyu/commit/e153eb761699cd5dedde3e93cbec94ec19379848) 2026-11-15 |
| 934 | 養精蓄銳 | `db7108455b18c2d81fb9f01d5225078a31e8e6cd28f53027bdf2b6ce4604c143` | 有* | [c074e79f](https://github.com/kckuo-ai/chengyu/commit/c074e79f991b922a048481e6be65f4157ac1943f) 2026-11-09 |
| 965 | 化險為夷 | `753e3199f1daf3200ba906e8249d63696de78689dac03d35c11fa20178856e88` | 有* | [7841d2be](https://github.com/kckuo-ai/chengyu/commit/7841d2befa2df08b3c7f169f633f36c29e07f9f0) 2026-11-09 |
| 968 | 風雨飄搖 | `6ca37277215f5c11dd5530c0a9481da012e838362642aa680d98b499c793e09f` | 有* | [bd1fb6f7](https://github.com/kckuo-ai/chengyu/commit/bd1fb6f7806ff197799efa5ded513b0a3890366c) 2026-11-09 |
| 975 | 九霄雲外 | `94a79de6e9067e2783906f7ae1be78c64213c17c3a8619201c38927b2976a75e` | 有* | [9043d272](https://github.com/kckuo-ai/chengyu/commit/9043d272ecfa24786a615086fd32f6e193ded2f2) 2026-11-10 |
| 978 | 因材施教 | `6a52e71ba0a40e02976771ca2535350518269377621c76fcffe04997b7584c84` | 有* | [16f8a1bb](https://github.com/kckuo-ai/chengyu/commit/16f8a1bbf9cd20df50d40bbeddce9b1b7bb5ae38) 2026-11-10 |
| 980 | 一目了然 | `43cc28c1b365e7d1127f2aae4acb189107457e24ac23240e5f4edb34bb29d911` | 有* | [8c934f1b](https://github.com/kckuo-ai/chengyu/commit/8c934f1b4bc267df8dc6f22fccf2357c3b89a827) 2026-11-10 |
| 981 | 好事多磨 | `926eed719fd8bf14c782a6e28a1028912fbe9fedd0943eaedf06f5fa2767b91f` | 有* | [507f89f6](https://github.com/kckuo-ai/chengyu/commit/507f89f63eff0e4e0141f689d3f1c050c9c9ca13) 2026-11-10 |
| 982 | 目光如炬 | `48ff14cc563c792c74895c999265570e37a6c784ed20144a25484fb6dd053518` | 有* | [c17feaa6](https://github.com/kckuo-ai/chengyu/commit/c17feaa620b003514399be8bcdc89b0c97ac3aa4) 2026-11-10 |
| 1000 | 肝腦塗地 | `fe747f1ec5e5d582fe8d126cafed9e9b0b03f8abc2bfb1f9f64e229f6d6c7df0` | 有 | [95fa23ae](https://github.com/kckuo-ai/chengyu/commit/95fa23ae53eee0563a5bfa1d40391d6d7c96eed1) 2026-11-15 |
| 1002 | 志同道合 | `b72df58b8af19a3b92124b4bfffaad67233ebfb56f7b0ca5bead8c077ee3cab1` | 有* | [007e3f9b](https://github.com/kckuo-ai/chengyu/commit/007e3f9b8b44a184306af9952e9e620e3c3a1028) 2026-11-11 |
| 1005 | 衣錦還鄉 | `b9928fcf36f13aa1c2a573a0e59a765a557ffef0464bc2867ff10319119460c3` | 有* | [2212afa9](https://github.com/kckuo-ai/chengyu/commit/2212afa9013262c6c24faf9ddcd9f36645802ff2) 2026-11-11 |
| 1023 | 適可而止 | `47d7c2edb01c4b90575f29caa34b7a599d78a14dfc11025035f8ba1e8e0c3e33` | 有* | [eec822e5](https://github.com/kckuo-ai/chengyu/commit/eec822e528e5a52e13c6926db8b1253e5b46cf6d) 2026-11-11 |
| 1025 | 賞心悅目 | `428814bc5516d968de51f595ebec6e1bba419424a805d0224dfe27fbe1013fa5` | 有* | [abf0be0f](https://github.com/kckuo-ai/chengyu/commit/abf0be0fb84d5c1ab1c8538e9aaeaa003d7ce4c1) 2026-11-11 |
| 1035 | 豐衣足食 | `95806e96a2e693b2bdd31c051b8f7647d0511a00f08054d2a6851790629555b1` | 有* | [7136b55f](https://github.com/kckuo-ai/chengyu/commit/7136b55fc5f199930b146959cabb7d13fcbfbfd8) 2026-11-12 |
| 1039 | 風調雨順 | `d8b4a1593b7e11d6781e84996d12f344d51e2b05bbf63342862457630d0ce241` | 有* | [3ec0dece](https://github.com/kckuo-ai/chengyu/commit/3ec0dece9d8106b4974b55e02117a6521690f906) 2026-11-12 |
| 1041 | 刻骨銘心 | `972dc0c5a2c70be15babd688472c49bfd829b0bc40856776af9a3d449a07553e` | 有* | [9bd335eb](https://github.com/kckuo-ai/chengyu/commit/9bd335ebcde6be614681150262efe7385b44e27f) 2026-11-12 |
| 1044 | 觸目驚心 | `7bdc989e4033bc814fd275c45fd3b25b5d5e9b028c2bc18f5bb2c27af535954c` | 有* | [266ef785](https://github.com/kckuo-ai/chengyu/commit/266ef7853ebae20e84bdf0ee7cb2da42d6a2d006) 2026-11-12 |
| 1046 | 委曲求全 | `08809675a675a687aa963f01cc148c887445df07161b612d257ca1a3a659ff67` | 有 | [c6cf2c20](https://github.com/kckuo-ai/chengyu/commit/c6cf2c20550adc8075cbedf880a455cf6b5406d3) 2026-11-15 |
| 1047 | 康莊大道 | `10d602abda9c15e58cd505f4cf9dddc74a86f8adf9a2e4f72f889aba9547b3f0` | 有* | [b3b0cdf1](https://github.com/kckuo-ai/chengyu/commit/b3b0cdf1edba537a936b15f2e496494816f917f5) 2026-11-12 |
| 1049 | 風塵僕僕 | `87fc577d87316e6f7f2cffb9f755aa57edcf7d1612b7540bd50451fa12cafebf` | 有* | [a20d7295](https://github.com/kckuo-ai/chengyu/commit/a20d7295af80a78105bc242561ef8974da99498c) 2026-11-12 |
| 1052 | 排山倒海 | `7d8d41f300cabe81c759dad333004f110eb995d6da902b4ecfc234df37350ecd` | 有* | [2eae0ff3](https://github.com/kckuo-ai/chengyu/commit/2eae0ff30f2db287313b95d4dcae7203507eed5a) 2026-11-12 |
| 1053 | 眾矢之的 | `69a720c6d1e8bd811ffb0ceb4013e51da18211ee2703660b84aa411b76e23e02` | 有 | [96d86eaf](https://github.com/kckuo-ai/chengyu/commit/96d86eaf2d1f17809bb01f5b72b0e108e9226af3) 2026-11-15 |
| 1054 | 情投意合 | `6951276ccac191e83bc371d232dc99596390dff53a1d55246ae4b88f4033d617` | 有* | [8ef7930c](https://github.com/kckuo-ai/chengyu/commit/8ef7930c0b3eaa2f18b26a09cfb67a94b734f550) 2026-11-12 |
| 1060 | 物極必反 | `170b2dd2f235e65d7dd7571c8311c4e75dc3d1882034d77bb9d642f95eb6fd90` | 有* | [184cab52](https://github.com/kckuo-ai/chengyu/commit/184cab5208d560783e7cc2a6ac03f0ea6e55a995) 2026-11-12 |
| 1064 | 魂不附體 | `13dcc699fecd20948ec31d117c62daf0a83297d0ecc8d9b02417c9b8bf151979` | 有* | [4008d7f8](https://github.com/kckuo-ai/chengyu/commit/4008d7f8052b6251e62102974eaf8231c9d14c7a) 2026-11-12 |
| 1066 | 物換星移 | `95567e98498dcae6680d8d5e9d09d2171b60f1b59b3b4aefeff255cf97495e3e` | 有* | [d1cec3f4](https://github.com/kckuo-ai/chengyu/commit/d1cec3f44c733dbdadd9596627e266ee7820f569) 2026-11-12 |
| 1067 | 執迷不悟 | `a24a2829df682d9608010f970c3a696a519a352c7ba421e821a23edbfcb976ac` | 有* | [cafcaa57](https://github.com/kckuo-ai/chengyu/commit/cafcaa5788091d869da2e2b4a8b8d18bcf37b065) 2026-11-12 |
| 1075 | 不假思索 | `a53551830f686fdebf1019aa00d06255da628571e6d2fd94f421d4ba7e97c5c5` | 有* | [d58f2fd9](https://github.com/kckuo-ai/chengyu/commit/d58f2fd9c4972b3c3e7b028d1afe85047d66a4b2) 2026-11-13 |
| 1076 | 不動聲色 | `b4f015dbcf5da0caa646fa0826cfb762e75b0a97a24803fb2f2e59307f8471d8` | 有* | [1c1a104a](https://github.com/kckuo-ai/chengyu/commit/1c1a104a55ba5a1a75680e17cf2c9db8d4f114c3) 2026-11-13 |
| 1078 | 輕諾寡信 | `2275dfca6e712739d18cd15089bb5cebf1dae63fa259677ea8ca515f34683748` | 有* | [dd774e15](https://github.com/kckuo-ai/chengyu/commit/dd774e15c27cc244be4f1a3ae6c8bd2a47f135b4) 2026-11-13 |
| 1079 | 冠冕堂皇 | `01247cd14138fe4557dea07f2439ff90e3cb0d5fe25a2d48b8e9b712a56e1cab` | 有* | [3c158d98](https://github.com/kckuo-ai/chengyu/commit/3c158d980673909518f3a84c9efea8a445134489) 2026-11-13 |
| 1080 | 大同小異 | `c5d1e221e52d52fdca709b5c39560d45c9fff5c7811e2a9d535a59b076c4986d` | 有* | [4783fdd7](https://github.com/kckuo-ai/chengyu/commit/4783fdd73626fd7f474699cf113320572c11fc3b) 2026-11-13 |
| 1081 | 大言不慚 | `d2be9764d4a7765726f740e2309c5920829f50de5d9673e938cfc788c859100e` | 有* | [a9defe05](https://github.com/kckuo-ai/chengyu/commit/a9defe050bfcf8a62e3befb54240b5ae5061de7c) 2026-11-13 |
| 1094 | 天真爛漫 | `bc82a13da1c4baa1890ccd9881fc8517a78184a297dfcb2f830ec38dfc1f865e` | 有* | [0e5890d7](https://github.com/kckuo-ai/chengyu/commit/0e5890d7170d96a1f67b0b89868bfabdafe77f25) 2026-11-13 |
| 1097 | 心平氣和 | `a589d26581943032339385f4c5f41655b93faec274e19d83543a6f1175e8f006` | 有* | [93b17e1d](https://github.com/kckuo-ai/chengyu/commit/93b17e1df2a5c092371d9e14fccf89347bef9bb2) 2026-11-13 |
| 1099 | 高瞻遠矚 | `b57aa0650b4d0967171819ee4b081193e80ab90ce6d3f1069cd98eb6fe67c60c` | 有* | [3f84a860](https://github.com/kckuo-ai/chengyu/commit/3f84a860233a137789fe4e04c611ed597fa55d4f) 2026-11-13 |
| 1103 | 心血來潮 | `27c60dcb864fbf78be74be78e7b530c93202c6f838088aa33c4c583ade89dcf6` | 有 | [2b2021ec](https://github.com/kckuo-ai/chengyu/commit/2b2021ecc2c0d997afe1831e93b25331ea2ec287) 2026-11-13 |
| 1104 | 盤根錯節 | `7644acb7debbf798badff9dd76c1bf894d4f555ce5f2a517cb1bea5479cc15ec` | 有 | [bb3dfadb](https://github.com/kckuo-ai/chengyu/commit/bb3dfadb3441d2007fa42445b9c2a27baf2a31ff) 2026-11-13 |
| 1107 | 平心靜氣 | `f73e30037d31e90811f2bd45ef9e787ce56604d671898eec921cf055297cb208` | 有 | [b7e5d14d](https://github.com/kckuo-ai/chengyu/commit/b7e5d14d379763d6b8335cad4552135364aee0d9) 2026-11-13 |
| 1111 | 隨遇而安 | `6b6851908498d992c8c9a844e764ddf9887a8ac04688b3f4494c4e68d8f00d41` | 有 | [5c92384d](https://github.com/kckuo-ai/chengyu/commit/5c92384df944549c5bfef03edb47a76550ad5fb8) 2026-11-13 |
| 1120 | 興師問罪 | `f378baf65d3fcd6ebf2e9f70da9bc5ed3b643664711b935225cd598ae9039feb` | 有 | [ea8b7fab](https://github.com/kckuo-ai/chengyu/commit/ea8b7faba2b273c3145e654ed12c20c76ed78490) 2026-11-13 |
| 1124 | 針鋒相對 | `1568afaa6d6eefc020dfb61d7c7567ff101f820c7a7496ddf1140ade7fa7a908` | 有 | [5a704ecd](https://github.com/kckuo-ai/chengyu/commit/5a704ecdb47b307376d0382c98c7a2a8db3a8dff) 2026-11-14 |
| 1126 | 安貧樂道 | `02c2b9e915f0eb8574e40ad3864444637c3fc733e9c0c58074658027791be3ca` | 有 | [fa26f5ad](https://github.com/kckuo-ai/chengyu/commit/fa26f5ada93e947993cd3559b88ede4af4d98b0f) 2026-11-14 |
| 1134 | 爾虞我詐 | `151fc7cc5d1de35f7b1f8caf300563065bd6d2b1fe0e1855d528871b05e5cb38` | 有 | [0da55baf](https://github.com/kckuo-ai/chengyu/commit/0da55bafd95e95296b41ad202b7512ba293a6ae2) 2026-11-14 |
| 1138 | 意氣用事 | `bdd1c2433f3bb3ab0b976d280b8816c0fb03c8f808a6882bfd9b1d234d08c989` | 有 | [428be8e8](https://github.com/kckuo-ai/chengyu/commit/428be8e83a4cfc6d73ce8bed99b8952958708d08) 2026-11-14 |
| 1142 | 求全責備 | `d43690d5d80e1b5ef627beb74bb441e6322e9326f58608ea4046152e19ea48f0` | 有 | [29e89c06](https://github.com/kckuo-ai/chengyu/commit/29e89c06862e578f18317237c18335dab3ba6c8d) 2026-11-14 |
| 1144 | 滔滔不絕 | `f15fd32e9e84c1e7b38bf90f12d54e907dbe2e1f1eee18555f8d42b27a17b154` | 有 | [c382f12b](https://github.com/kckuo-ai/chengyu/commit/c382f12bf6ee31e3a48d0de9a4cc37e20adda835) 2026-11-14 |
| 1147 | 楚楚可憐 | `725c607a5b850a442da53469414f2c164d1856f5f03f73e21583e2d1ac3ba9c7` | 有 | [dda0cbff](https://github.com/kckuo-ai/chengyu/commit/dda0cbffb8e2e614087b265a0b369e832df6ff26) 2026-11-14 |
| 1148 | 無濟於事 | `dc177c888383404bad7d9dbc36ec540071c751269e72d1eb7d9f5c18505986ab` | 有 | [727c463b](https://github.com/kckuo-ai/chengyu/commit/727c463bed664fa3c2adb6781608958c80d1415d) 2026-11-14 |
| 1153 | 言聽計從 | `c0d8002a25830755a2a99bbc94ee0799e6b4745b992fe3f4f7f0f3eee3a7df5c` | 有 | [734eff7e](https://github.com/kckuo-ai/chengyu/commit/734eff7ed6f2129a4e299e70e7753aa9fa104c63) 2026-11-14 |
| 1156 | 信手拈來 | `2ac95abb5e9c35c7604d81c546b2b9dc002aabdd65777e3ef7ce2ae1d9a272b4` | 有 | [79214527](https://github.com/kckuo-ai/chengyu/commit/792145278f707521dde3b1c2f620d840e214e26d) 2026-11-14 |
| 1159 | 盛氣凌人 | `b759cf9c40b4127b55594ad4ce3a8041bc2e167853239701d5d837f8c0e0a8da` | 有 | [2e644f7b](https://github.com/kckuo-ai/chengyu/commit/2e644f7bd258fff695d54dee41ec1a55f539d3a8) 2026-11-14 |
| 1161 | 迥然不同 | `cbc997075030c5b3e0d90fe1ea5ac09dc1310848d79c7ac81c518761c678a38a` | 有 | [20446fc2](https://github.com/kckuo-ai/chengyu/commit/20446fc253fcb1b63874ddd599d710b5daffa287) 2026-11-15 |
| 1162 | 如出一轍 | `1046d5934a194927db434f2ccd10fe6bf144f2f0c75d2fc3de3c13602146dc63` | 有 | [a513896b](https://github.com/kckuo-ai/chengyu/commit/a513896b03e1eb4c1f7b0ada764e30ae166dd884) 2026-11-15 |
