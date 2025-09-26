# 第1章: p5.jsの基礎とセットアップ

## はじめに

p5.jsは、アーティストやデザイナー、教育者、そしてプログラミング初心者のために作られたJavaScriptライブラリです。複雑な設定なしに、すぐにクリエイティブなプログラミングを始められます。

## p5.jsとは何か

p5.jsは、Processing言語のJavaScript版として開発されました。主な特徴は：

- **簡単な構文**: 複雑な設定なしにグラフィックスを描画できます
- **Web標準**: HTMLやCSSと組み合わせて使えます
- **豊富な機能**: 2D/3Dグラフィックス、音声、映像処理が可能
- **オープンソース**: 無料で使え、コミュニティが活発

## 開発環境のセットアップ

### 方法1: オンラインエディタを使う（推奨）

最も簡単な方法は、[p5.js Web Editor](https://editor.p5js.org/)を使うことです。

1. ブラウザで https://editor.p5js.org/ にアクセス
2. すぐにコーディングを開始できます
3. 「▶」ボタンでプログラムを実行

### 方法2: ローカル環境で開発する

HTMLファイルを作成して、p5.jsライブラリを読み込みます。

```html
<!DOCTYPE html>
<html lang="ja">
<head>
    <meta charset="UTF-8">
    <title>My p5.js Sketch</title>
    <!-- p5.jsライブラリの読み込み -->
    <script src="https://cdn.jsdelivr.net/npm/p5@1.7.0/lib/p5.js"></script>
</head>
<body>
    <script>
        // ここにp5.jsのコードを書きます
        function setup() {
            createCanvas(400, 400);  // 400x400ピクセルのキャンバスを作成
        }

        function draw() {
            background(220);  // 背景をグレーに設定
        }
    </script>
</body>
</html>
```

## 最初のスケッチを作る

p5.jsでは、プログラムのことを「スケッチ」と呼びます。基本的なスケッチを作ってみましょう。

### サンプルコード1: Hello, p5.js!

```javascript
// setup関数は、プログラム開始時に一度だけ実行される
function setup() {
    // 幅400ピクセル、高さ300ピクセルのキャンバスを作成
    createCanvas(400, 300);

    // 背景色を白に設定（0-255の値、255が白）
    background(255);

    // テキストのサイズを32ピクセルに設定
    textSize(32);

    // テキストの色を黒に設定（0が黒）
    fill(0);

    // テキストを中央揃えに設定
    textAlign(CENTER, CENTER);

    // "Hello, p5.js!"を画面中央に表示
    text("Hello, p5.js!", width/2, height/2);
}

// draw関数は、setup後に繰り返し実行される（デフォルトで秒間60回）
function draw() {
    // この例では何も描画しない
}
```

## setup()とdraw()関数の理解

p5.jsの基本構造は、2つの重要な関数で成り立っています。

### setup()関数

- プログラム開始時に**一度だけ**実行されます
- キャンバスのサイズ設定
- 初期設定（色、フォントなど）
- 変数の初期化

### draw()関数

- setup()の後、**繰り返し**実行されます
- デフォルトで秒間60回（60fps）
- アニメーションや継続的な描画に使用

### サンプルコード2: 動く円

```javascript
// 円のX座標を保存する変数
let circleX = 0;

function setup() {
    // 600x400ピクセルのキャンバスを作成
    createCanvas(600, 400);

    // 円の塗りつぶし色を青に設定（R:100, G:150, B:255）
    fill(100, 150, 255);

    // 円の輪郭線をなしに設定
    noStroke();
}

function draw() {
    // 背景を薄いグレーで塗りつぶし（前のフレームの描画を消す）
    background(240);

    // 円を描画（X座標:circleX, Y座標:200, 直径:50）
    circle(circleX, 200, 50);

    // 円のX座標を2ピクセル右に移動
    circleX = circleX + 2;

    // 円が画面右端を超えたら左端に戻す
    if (circleX > width + 25) {  // width は キャンバスの幅
        circleX = -25;  // 円の半径分左にずらしてスタート
    }
}
```

### サンプルコード3: マウスを追いかける円

```javascript
function setup() {
    // 500x500ピクセルの正方形キャンバスを作成
    createCanvas(500, 500);

    // 背景を黒に設定
    background(0);
}

function draw() {
    // 半透明の黒で背景を塗る（軌跡効果）
    background(0, 10);  // 第2引数は透明度（0-255）

    // 円の塗りつぶし色を設定（ピンク）
    fill(255, 100, 150);

    // 輪郭線なし
    noStroke();

    // マウスの位置に円を描画
    // mouseXとmouseYは、p5.jsが提供する特別な変数
    circle(mouseX, mouseY, 30);
}
```

### サンプルコード4: カラフルなパターン

```javascript
function setup() {
    // 400x400ピクセルのキャンバスを作成
    createCanvas(400, 400);

    // 背景を白に設定
    background(255);

    // draw関数を1秒間に10回だけ実行するよう設定
    frameRate(10);
}

function draw() {
    // ランダムな位置を決定
    // random(最小値, 最大値)は、範囲内のランダムな数値を返す
    let x = random(0, width);   // 0からキャンバス幅までのランダムな値
    let y = random(0, height);  // 0からキャンバス高さまでのランダムな値

    // ランダムな色を設定
    let r = random(0, 255);  // 赤成分
    let g = random(0, 255);  // 緑成分
    let b = random(0, 255);  // 青成分

    // 塗りつぶし色を設定（半透明）
    fill(r, g, b, 100);  // 最後の100は透明度

    // 輪郭線なし
    noStroke();

    // ランダムなサイズの円を描画
    let size = random(10, 50);
    circle(x, y, size);
}
```

### サンプルコード5: インタラクティブな描画

```javascript
// 描画モードを保存する変数
let isDrawing = false;

function setup() {
    // 600x400のキャンバスを作成
    createCanvas(600, 400);

    // 背景を白に設定
    background(255);

    // 説明テキストを表示
    fill(0);
    textAlign(CENTER);
    text("マウスをクリック＆ドラッグで描画", width/2, 20);
}

function draw() {
    // マウスが押されている場合のみ描画
    if (isDrawing) {
        // 線の太さを設定
        strokeWeight(3);

        // 線の色を黒に設定
        stroke(0);

        // 前のマウス位置から現在のマウス位置まで線を引く
        // pmouseXとpmouseYは、前フレームのマウス位置
        line(pmouseX, pmouseY, mouseX, mouseY);
    }
}

// マウスが押された時に呼ばれる関数
function mousePressed() {
    isDrawing = true;
}

// マウスが離された時に呼ばれる関数
function mouseReleased() {
    isDrawing = false;
}
```

## p5.jsの座標系

p5.jsの座標系を理解することは重要です：

- **原点(0,0)**: 左上角
- **X座標**: 右に行くほど大きくなる
- **Y座標**: 下に行くほど大きくなる

```javascript
function setup() {
    createCanvas(400, 300);
    background(255);

    // 座標系を視覚化
    strokeWeight(2);

    // 原点に赤い円
    fill(255, 0, 0);
    circle(0, 0, 20);
    text("(0,0)", 30, 20);

    // 中央に青い円
    fill(0, 0, 255);
    circle(width/2, height/2, 20);
    text(`(${width/2},${height/2})`, width/2 + 30, height/2);

    // 右下に緑の円
    fill(0, 255, 0);
    circle(width, height, 20);
    text(`(${width},${height})`, width - 80, height - 10);
}
```

## よく使う基本関数

### キャンバス関連
- `createCanvas(width, height)`: キャンバスを作成
- `background(color)`: 背景色を設定
- `clear()`: キャンバスをクリア

### 色の設定
- `fill(r, g, b)`: 塗りつぶし色を設定
- `stroke(r, g, b)`: 輪郭線の色を設定
- `noFill()`: 塗りつぶしなし
- `noStroke()`: 輪郭線なし
- `strokeWeight(weight)`: 線の太さを設定

### 基本図形
- `circle(x, y, diameter)`: 円を描画
- `rect(x, y, width, height)`: 四角形を描画
- `line(x1, y1, x2, y2)`: 線を描画
- `point(x, y)`: 点を描画

### テキスト
- `text(string, x, y)`: テキストを描画
- `textSize(size)`: テキストサイズを設定
- `textAlign(horizontal, vertical)`: テキストの配置を設定

## 練習問題

### 問題1: 基本的なスケッチ
400x400ピクセルのキャンバスに、中心に直径100ピクセルの赤い円を描いてください。

### 問題2: 複数の図形
キャンバス上に、異なる色の3つの円を横一列に並べて描いてください。

### 問題3: アニメーション
円が上から下に落ちていくアニメーションを作成してください。下端に達したら上端から再スタートするようにしてください。

### 問題4: マウスインタラクション
マウスの位置に応じて円の大きさが変わるプログラムを作成してください。

### 問題5: カウンター表示
画面に数字を表示し、1秒ごとに1ずつ増えていくカウンターを作成してください。

## 解答

### 解答1: 基本的なスケッチ

```javascript
function setup() {
    // 400x400のキャンバスを作成
    createCanvas(400, 400);

    // 背景を白に
    background(255);

    // 塗りつぶしを赤に設定
    fill(255, 0, 0);

    // 輪郭線なし
    noStroke();

    // 中心に円を描画（中心座標は200,200、直径100）
    circle(200, 200, 100);
}
```

### 解答2: 複数の図形

```javascript
function setup() {
    createCanvas(500, 300);
    background(240);

    // 輪郭線なし
    noStroke();

    // 赤い円
    fill(255, 0, 0);
    circle(125, 150, 80);

    // 緑の円
    fill(0, 255, 0);
    circle(250, 150, 80);

    // 青い円
    fill(0, 0, 255);
    circle(375, 150, 80);
}
```

### 解答3: アニメーション

```javascript
// 円のY座標を保存する変数
let ballY = 0;
// 落下速度
let speed = 3;

function setup() {
    createCanvas(400, 500);
    fill(255, 100, 0);  // オレンジ色
    noStroke();
}

function draw() {
    // 背景を描画（前のフレームを消す）
    background(220);

    // 円を描画
    circle(200, ballY, 40);

    // Y座標を更新（下に移動）
    ballY = ballY + speed;

    // 画面下端を超えたら上端に戻す
    if (ballY > height + 20) {  // 円の半径分余裕を持たせる
        ballY = -20;
    }
}
```

### 解答4: マウスインタラクション

```javascript
function setup() {
    createCanvas(500, 500);
    fill(100, 200, 255);  // 水色
    noStroke();
}

function draw() {
    background(240);

    // マウスのX座標を円の直径にマップ
    // map(値, 元の最小, 元の最大, 新しい最小, 新しい最大)
    let diameter = map(mouseX, 0, width, 10, 200);

    // マウスの位置に可変サイズの円を描画
    circle(mouseX, mouseY, diameter);

    // 情報テキストを表示
    fill(0);
    textAlign(LEFT);
    text(`円の直径: ${Math.round(diameter)}px`, 10, 20);
}
```

### 解答5: カウンター表示

```javascript
// カウンター変数
let counter = 0;
// 最後に更新した時刻を記録
let lastTime = 0;

function setup() {
    createCanvas(400, 200);

    // テキストの設定
    textSize(48);
    textAlign(CENTER, CENTER);
    fill(0);
}

function draw() {
    background(255);

    // 現在の時刻を取得（ミリ秒）
    let currentTime = millis();

    // 1000ミリ秒（1秒）経過したかチェック
    if (currentTime - lastTime > 1000) {
        counter = counter + 1;  // カウンターを増やす
        lastTime = currentTime;  // 最終更新時刻を更新
    }

    // カウンターを表示
    text(counter, width/2, height/2);

    // 追加情報
    textSize(16);
    text("1秒ごとにカウントアップ", width/2, height - 30);
}
```

## まとめ

第1章では、p5.jsの基礎を学びました：

- p5.jsの概要と開発環境のセットアップ
- setup()とdraw()関数の役割
- 基本的な描画とアニメーション
- マウスインタラクションの基礎
- 座標系の理解

これらの基礎知識は、これから学ぶすべての内容の土台となります。次の章では、より詳しく図形の描画について学んでいきます。