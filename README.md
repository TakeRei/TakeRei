<p align="center">
  <img src="./assets/header.svg" alt="Hi, I'm TakeRei - XR Developer / MR x Projection Mapping" width="100%">
</p>

# こんにちは、竹澤麗加(TakeRei)です 👋
金沢工業大学 大学院 修士1年(2028年3月修了予定)です。XR(特にMR)コンテンツとプロジェクションマッピング（PM）の企画から実装・改善まで一貫して取り組んでいます。

> 💡 **大切にしていること**<br>
> 体験する人の視点に立って「何が求められているのか」を考え、相手の思いを汲み取って、具体的な形にすること。

**目次**: [代表作](#-featured-works-ー-代表作) ・ [研究](#-research-ー-修士研究進行中) ・ [Skills](#-skills) ・ [Experience](#-experience) ・ [Archive](#-archive-ー-その他の作品)

---

## ⭐ Featured Works ー 代表作

### 🥽 MR｜食器洗い支援システム(HoloLens 2)

**食器洗いを、楽しく続けたくなる体験に変える。**<br>
体験者は見習い魔法使い。HoloLens 2を着けると食器に「呪い」の汚れが現れ、対応する呪文を唱えて浄化しながら、実際の食器を洗っていきます。

<table>
  <tr>
    <td width="60%" align="center"><img src="./assets/works/mr-game-2.gif" alt="HoloLens 2 向けMR食器洗い支援システムのエフェクトとリザルト画面" width="100%"><br>HoloLens 2 から見た映像</td>
    <td width="40%" align="center"><img src="./assets/photos/hololens-dish.jpg" alt="キッチンでHoloLens 2を装着して食器洗い支援システムを体験している様子" width="100%"><br>体験中の様子</td>
  </tr>
</table>

| 項目 | 内容 |
| --- | --- |
| 制作 | 個人制作(企画・実装・評価の設計と実施・改善)|
| 時期 | 2025年に制作 → 2026年に大学院の授業「インターフェースデザイン特論」で評価・改善 |
| 使用技術 | Unity / C# / MRTK 2 / Mixed Reality OpenXR Plugin(ハンドトラッキング・音声認識)|
| リポジトリ | [TakeRei/Dishwashing](https://github.com/TakeRei/Dishwashing) |

**🔍 課題 ー 初回評価で見えた3つのつまずき**<br>
プロトコル分析・ヒューリスティック評価・アンケート(14人)で、体験者の発言と数字の両方から課題を特定しました。

| 課題 | 原因に合わせた直し方 |
| --- | --- |
| ① 何をすればいいか、どう終わればいいか分からない | 現在の手順を示す **進行ガイド** を常に表示し、ヘルプを探さなくても次の行動が分かるようにした |
| ② 文字やUIが見えにくい | 文字を拡大し、見やすい位置は人によって違うため **UIが体験者の視線に追従** する形にした |
| ③ 呪文が聞き取られず、集中が途切れる | 認識率を測ると約94%と高く、原因は声の大きさによる聞き取り漏れだった。精度改善ではなく **失敗したときの案内** を改善した |

**📊 結果 ー 改善前後で比較(パフォーマンス測定は各11人)**

| 指標 | 改善前 | 改善後 |
| --- | ---: | ---: |
| 初回タスク完了時間 | 44.7秒 | **24.9秒** |
| ヘルプの使用回数 | 2.5回 | **0.4回** |
| 体験全体の所要時間 | 126秒 | **74秒** |
| ヒューリスティック評価(50点満点) | 26点 | **36点** |
| アンケート「操作方法は理解しやすかった」(5段階) | 3.6 | **4.6** |

呪文の聞き取り率(約94%)は保ったまま、操作性が向上しました。改善後に追加した「コンテンツを楽しいと感じた」の評価は4.6です。

**🔁 次の改善**<br>
改善後の評価で、ボタンの位置が遠い・説明の表示を好きな場所に動かしたい・CGの追従が遅れる、という新しい課題が見つかりました。UI配置の最適化、表示位置の調整機能、追従性能の改善につなげていきます。

---

### 📽️ プロジェクションマッピング｜寺の鐘楼への投影

**寺の鐘楼に四季を映し、人と地域を「ツナグ」。**<br>
地域の魅力を発信するイベントで、デジタル技術を使った体験を自ら企画・提案しました。

<p align="center">
  <img src="./assets/works/pm-belltower.gif" alt="寺の鐘楼へのプロジェクションマッピング" width="80%">
</p>

| 項目 | 内容 |
| --- | --- |
| 制作 | インターンシップでのチーム制作 |
| 自分の役割 | 企画提案・映像制作・寺院との交渉 |
| 使用技術 | Adobe After Effects(未経験から独学) |

**👥 チームづくり**

- 企画を提案したうえで、同じインターンの仲間に声をかけて協力を依頼
- 地域の方へのヒアリング(どんな表現を見たいか、どこなら足を運びたいか)と、投影場所の検討・当日の機材設営を一緒に担ってもらった

**🎯 地域の声から表現を決める**

- ヒアリングをもとに、地域のシンボルである寺の鐘楼への投影を発案し、寺院と自ら交渉
- 「地域らしさを大切にしてほしい」という声から、その土地の **四季** をテーマに設定

**🛠 手法 ー 投影面の制約に合わせた工夫**

- 投影できる面が小さいため、細かい描写は避け、色の変化と線・図形の動きでひと目で伝わる表現にした
- 1台のプロジェクターで2方向から投影し、迫力を出した
- 落ち着いた雰囲気を崩さないよう、ピアノアレンジ曲に合わせて映像を変化させた
- After Effectsも投影も初めてだったため、何度も投影テストをして見え方を確かめながら仕上げた

**✨ 届けるまでと結果**<br>
地元の演奏イベントの後に時間をもらえるよう交渉し、来場者に上映を宣伝。上映前はチームで周辺に立って会場へ案内しました。幅広い世代の方に楽しんでいただき、「感動した」「来年もやってほしい」という声をいただきました。

---

## 🔬 Research ー 修士研究(進行中)

> 📝 こちらは、大学院で取り組んでいる **研究テーマ** です。

<p align="center">
  <img src="./assets/research.svg" alt="MRの装着者と非装着者が、投影映像を通して同じ仮想キャラクターを共有するイメージ図" width="80%">
</p>

| 項目 | 内容 |
| --- | --- |
| テ&#8288;ー&#8288;マ | MR × プロジェクションマッピングによる空間共有体験 |
| 目的 | MRでしか見えない仮想オブジェクトを投影映像でも表現し、デバイスの装着者と非装着者が同じ空間で体験を共有できる手法を提案する |
| 問い | MR空間での操作とその結果を、PMでどう見せれば非装着者にも伝わるか |

---

## 🛠 Skills

| 分野 | 技術 |
| --- | --- |
| 言語 | C# |
| ゲームエンジン | Unity |
| XR デバイス | HoloLens 2 / Meta Quest 2 / Meta Quest 3 / VIVE Focus 3 / Magic Leap 1 |
| 3D・空間スキャン | Blender / Matterport |
| 映像・インタラクティブ | TouchDesigner / Adobe After Effects / Adobe Photoshop |

---

## 💼 Experience

| 期間 | 内容 |
| --- | --- |
| 2022.05 〜 | 学内インターン |
| 2022.10 〜 | 株式会社スマートホテルソリューションズ 長期インターン |
| 2024.10 〜 2025.03 | 株式会社システムサポート 長期インターン |

---

## 🗂 Archive ー その他の作品

<table>
  <tr>
    <td width="25%" align="center"><img src="./assets/works/mr-tumiki.gif" alt="HoloLens 2 向けMR積み木の体験映像" width="100%"><br><sub><b><a href="https://github.com/TakeRei/TumikiMR">MR積み木</a></b><br>HoloLens 2</sub></td>
    <td width="25%" align="center"><img src="./assets/works/mr-3dsmile.gif" alt="HoloLens 2 向けMRコンテンツ3Dsmileの体験映像" width="100%"><br><sub><b><a href="https://github.com/TakeRei/3Dsmile">3Dsmile</a></b><br>HoloLens 2</sub></td>
    <td width="25%" align="center"><img src="./assets/works/mr-schoolnavi.gif" alt="キャンパスの3Dマップで建物を案内するSchoolNavigationの体験映像" width="100%"><br><sub><b><a href="https://github.com/TakeRei/SchoolNavigation">SchoolNavigation</a></b><br>HoloLens 2 + Blender</sub></td>
    <td width="25%" align="center"><img src="./assets/works/mr-kyodo.gif" alt="石川県の郷土料理を題材にしたHoloLens 2 向けMRコンテンツの体験映像" width="100%"><br><sub><b>イヌワシ様と魔法の郷土料理</b><br>HoloLens 2 + Blender</sub></td>
  </tr>
  <tr>
    <td width="25%" align="center"><img src="./assets/works/mr-room.gif" alt="Meta Quest 3 + mocopi のMRコンテンツの体験映像" width="100%"><br><sub><b>水に波紋が広がるMR</b><br>Meta Quest 3 + mocopi</sub></td>
    <td width="25%" align="center"><img src="./assets/works/pm-yaizu.gif" alt="商業施設の外壁へのプロジェクションマッピング" width="100%"><br><sub><b>商業施設の外壁への投影</b><br>Blender + MadMapper</sub></td>
    <td width="25%" align="center"><img src="./assets/works/pm-school.gif" alt="学校校舎の壁面へのプロジェクションマッピング" width="100%"><br><sub><b>学校校舎の壁面への投影</b><br>Blender + MadMapper</sub></td>
    <td width="25%" align="center"><img src="./assets/works/pm-interactive.gif" alt="体験者の動きに反応するインタラクティブな投影コンテンツ" width="100%"><br><sub><b>インタラクティブPM</b><br>TouchDesigner</sub></td>
  </tr>
</table>

<details>
<summary>📸 制作・体験の様子(クリックで開く)</summary>
<br>
<table>
  <tr>
    <td width="33%" align="center"><img src="./assets/photos/vive.jpg" alt="VIVE Focus 3でVRコンテンツを体験している様子" width="100%"><br><sub>体験中の様子(VIVE Focus 3)</sub></td>
    <td width="33%" align="center"><img src="./assets/photos/projector.jpg" alt="プロジェクションマッピングの投影準備をしている様子" width="100%"><br><sub>PM投影の準備</sub></td>
    <td width="33%" align="center"><img src="./assets/photos/pm-live.jpg" alt="商業施設の外壁への投影中に操作している様子" width="100%"><br><sub>商業施設での投影中の様子</sub></td>
  </tr>
</table>
</details>

---
<sub>※ このアカウントは、作品を就職活動用に整理して2026年に新しく作成したものです。制作は学部2年次(2023年)から続けています。</sub>
