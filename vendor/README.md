# /vendor ― 教材で使うプログラム部品

学校のネットワークで外部の配信サービス（cdnjs・jsDelivr など）が止められても教材が動くように、プログラム部品をこのサイトの中に置いています。

| 部品 | 版 | ファイル | 使っている教材 | ライセンス |
|---|---|---|---|---|
| three.js | 0.128.0（r128） | `/vendor/three-0.128.0/three.min.js` | 工業立地論を3Dで学ぶ | MIT |
| D3.js | 7.9.0 | `/vendor/d3-7.9.0/d3.min.js` | 世界の雨温図・ハイサーグラフ マップ | ISC |
| TopoJSON Client | 3.1.0 | `/vendor/topojson-client-3.1.0/topojson-client.min.js` | 世界の雨温図・ハイサーグラフ マップ | ISC |
| フォント Shippori Mincho B1（ExtraBold 800） | 3.110 | `/vendor/shippori-mincho-b1-3.110/ShipporiMinchoB1-ExtraBold.woff2` | トップページ | SIL OFL 1.1 |
| フォント Zen Kaku Gothic New（Medium 500・Bold 700） | 1.002 | `/vendor/zen-kaku-gothic-new-1.002/ZenKakuGothicNew-Medium.woff2`・`ZenKakuGothicNew-Bold.woff2` | トップページ | SIL OFL 1.1 |

- プログラム部品は npm の公式パッケージから取り出したもので、配布元の整合性ハッシュ（sha512）と一致することを確かめています。
- フォントは、サイト刷新の引き継ぎ資料に同梱されていたもの（日本語の文字を収めた woff2）。中の名前情報（著作権・版）は配布元と一致する。
- 各フォルダの `LICENSE` は、配布元のライセンス文です。消さないでください。
- 新しい部品や新しい版を足すときは、`/vendor/<部品名>-<版>/` に置き、この表に1行足します。古い版を使っている教材があるうちは、古いフォルダを消さないでください。
