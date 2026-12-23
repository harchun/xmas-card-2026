# 熊大的聖誕賀卡

一張可以拆開、走進去的 3D 聖誕賀卡，用 Three.js 製作。
拆開熊掌封蠟，穿過一層層紙雕，陪小熊走過 2026 年的春、夏、秋、冬。

## 在自己的電腦上打開

直接用瀏覽器打開 `index.html`（需要連網載入 Three.js 與字型），或在這個資料夾執行：

```
python -m http.server 8000
```

再打開 <http://localhost:8000>。

## 檔案

- `index.html`：畫面、動畫與劇情
- `audio.js`：配樂與音效（MP3，以 base64 存放）
- `preview.jpg`、`icon.png`：分享網址時的預覽圖與小圖示

## 流暢度

載入時會在觀看者的裝置上實際試畫幾格，從四個畫質等級挑出最適合的；播放中若變慢才會再往下調。
模型依「在畫面上有多大」切換精細度，湖面倒影與鏡頭外的東西用精簡版或不畫，近看的細節不變。

## 聲音素材

- 配樂：*We Wish You a Merry Christmas*，Kevin MacLeod（[incompetech.com](https://incompetech.com)），以 [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) 授權，經剪裁與音量調整
- 音效：[Kenney](https://kenney.nl)、qubodup、rubberduck 等人發布於 [OpenGameArt](https://opengameart.org)（CC0）
- 雪橇鈴：The Midnite Wolf，Wikimedia Commons（CC0）
- 翻頁聲：planish；煙火聲：ezwa，Wikimedia Commons（公有領域）
