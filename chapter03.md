# 第3章: 色と塗りつぶし

## はじめに

この章では、p5.jsにおける色の扱い方を学びます。RGB色システムの理解、透明度の設定、グラデーション効果など、作品に彩りを加える技術を習得します。

## RGB色の仕組み

RGBは、Red（赤）、Green（緑）、Blue（青）の3つの原色を組み合わせて色を表現するシステムです。

### RGB値の範囲

- 各色の値: 0～255（256段階）
- 0: その色成分なし
- 255: その色成分最大

### サンプルコード1: RGB色の基本

```javascript
function setup() {
    createCanvas(600, 400);
    background(255);  // 白

    noStroke();

    // 赤（R:255, G:0, B:0）
    fill(255, 0, 0);
    rect(50, 50, 100, 100);
    fill(0);
    text("赤 (255,0,0)", 60, 170);

    // 緑（R:0, G:255, B:0）
    fill(0, 255, 0);
    rect(200, 50, 100, 100);
    fill(0);
    text("緑 (0,255,0)", 210, 170);

    // 青（R:0, G:0, B:255）
    fill(0, 0, 255);
    rect(350, 50, 100, 100);
    fill(0);
    text("青 (0,0,255)", 360, 170);

    // 混色の例
    // 黄色（赤＋緑）
    fill(255, 255, 0);
    rect(50, 220, 100, 100);
    fill(0);
    text("黄 (255,255,0)", 55, 340);

    // マゼンタ（赤＋青）
    fill(255, 0, 255);
    rect(200, 220, 100, 100);
    fill(0);
    text("マゼンタ", 210, 340);
    text("(255,0,255)", 205, 355);

    // シアン（緑＋青）
    fill(0, 255, 255);
    rect(350, 220, 100, 100);
    fill(0);
    text("シアン", 365, 340);
    text("(0,255,255)", 355, 355);
}
```

### サンプルコード2: グレースケール

```javascript
function setup() {
    createCanvas(600, 200);
    noStroke();

    // グレースケールのグラデーション
    for(let i = 0; i <= 10; i++) {
        let grayValue = map(i, 0, 10, 0, 255);
        fill(grayValue);  // 単一の値でグレー指定
        rect(i * 55, 50, 50, 100);

        // 値を表示
        fill(128);  // 中間のグレー
        textAlign(CENTER);
        text(Math.round(grayValue), i * 55 + 25, 170);
    }

    // タイトル
    fill(0);
    textAlign(CENTER);
    text("グレースケール: 黒(0) から 白(255)", width/2, 30);
}
```

## fill()とstroke()の使い方

### サンプルコード3: fillとstrokeの組み合わせ

```javascript
function setup() {
    createCanvas(600, 400);
    background(240);

    // 塗りつぶしあり、輪郭線あり
    fill(255, 100, 100);
    stroke(0);
    strokeWeight(3);
    rect(50, 50, 100, 100);

    // 塗りつぶしなし、輪郭線あり
    noFill();
    stroke(0, 0, 255);
    strokeWeight(5);
    rect(200, 50, 100, 100);

    // 塗りつぶしあり、輪郭線なし
    fill(100, 255, 100);
    noStroke();
    rect(350, 50, 100, 100);

    // 異なる塗りと輪郭の色
    fill(255, 255, 0);
    stroke(255, 0, 0);
    strokeWeight(8);
    circle(100, 250, 80);

    // グラデーション風（同心円）
    noStroke();
    for(let i = 10; i > 0; i--) {
        let blue = map(i, 0, 10, 100, 255);
        fill(100, 150, blue);
        circle(250, 250, i * 10);
    }

    // カラフルな輪郭線
    noFill();
    for(let i = 0; i < 10; i++) {
        stroke(random(255), random(255), random(255));
        strokeWeight(2);
        circle(400, 250, 20 + i * 10);
    }
}
```

### サンプルコード4: 動的な色の変化

```javascript
let hue = 0;  // 色相

function setup() {
    createCanvas(500, 400);
    colorMode(HSB, 360, 100, 100);  // HSBモードに変更
}

function draw() {
    background(0, 0, 100);  // 白

    // HSB（色相、彩度、明度）で色を指定
    fill(hue, 80, 80);
    noStroke();

    // 中央に大きな円
    circle(width/2, height/2, 200);

    // 周りに小さい円
    for(let angle = 0; angle < 360; angle += 30) {
        let x = width/2 + cos(radians(angle)) * 150;
        let y = height/2 + sin(radians(angle)) * 150;

        // 色相をずらす
        fill((hue + angle) % 360, 80, 80);
        circle(x, y, 50);
    }

    // 色相を更新
    hue = (hue + 1) % 360;

    // 情報表示
    colorMode(RGB);  // テキスト表示用にRGBに戻す
    fill(0);
    textAlign(CENTER);
    text("HSBカラーモード: 色相が回転", width/2, 30);
}
```

## 透明度の設定

### サンプルコード5: アルファ値（透明度）

```javascript
function setup() {
    createCanvas(600, 400);
    background(255);

    noStroke();

    // 不透明から透明へのグラデーション
    for(let i = 0; i < 10; i++) {
        let alpha = map(i, 0, 9, 255, 0);
        fill(255, 0, 0, alpha);  // 赤色with透明度
        rect(50 + i * 20, 50, 30, 100);
    }

    // 重なり合う半透明の円
    fill(255, 0, 0, 100);  // 半透明の赤
    circle(150, 250, 100);

    fill(0, 255, 0, 100);  // 半透明の緑
    circle(200, 250, 100);

    fill(0, 0, 255, 100);  // 半透明の青
    circle(175, 290, 100);

    // 透明度の違いを比較
    fill(0, 0, 255, 255);  // 完全不透明
    rect(350, 50, 80, 80);
    text("255", 370, 145);

    fill(0, 0, 255, 170);  // 2/3不透明
    rect(350, 160, 80, 80);
    text("170", 370, 255);

    fill(0, 0, 255, 85);   // 1/3不透明
    rect(350, 270, 80, 80);
    text("85", 375, 365);

    // 背景のチェックパターン（透明度確認用）
    stroke(200);
    strokeWeight(1);
    for(let x = 340; x < 440; x += 10) {
        line(x, 40, x, 360);
    }
    for(let y = 40; y < 360; y += 10) {
        line(340, y, 440, y);
    }
}
```

### サンプルコード6: トレイル効果

```javascript
function setup() {
    createCanvas(600, 400);
    background(0);
}

function draw() {
    // 半透明の黒で背景を塗る（トレイル効果）
    fill(0, 20);  // 透明度20
    noStroke();
    rect(0, 0, width, height);

    // マウスに追従する円
    let r = map(mouseX, 0, width, 0, 255);
    let g = map(mouseY, 0, height, 0, 255);
    let b = map(mouseX + mouseY, 0, width + height, 0, 255);

    fill(r, g, b);
    noStroke();
    circle(mouseX, mouseY, 50);

    // 説明テキスト
    fill(255);
    textAlign(CENTER);
    text("マウスを動かして軌跡を描く", width/2, 30);
}
```

## カラーモード

p5.jsでは、RGB以外にもHSB（色相・彩度・明度）モードが使えます。

### サンプルコード7: HSBカラーモード

```javascript
function setup() {
    createCanvas(600, 400);

    // 左半分: RGBモード
    colorMode(RGB);
    noStroke();

    // RGBのグラデーション
    for(let i = 0; i < 100; i++) {
        let r = map(i, 0, 100, 255, 0);
        let g = map(i, 0, 100, 0, 255);
        fill(r, g, 0);
        rect(i * 3, 50, 3, 100);
    }

    fill(0);
    text("RGBモード", 150, 170);

    // 右半分: HSBモード
    colorMode(HSB, 360, 100, 100);

    // 色相のグラデーション（虹色）
    for(let i = 0; i < 100; i++) {
        let hue = map(i, 0, 100, 0, 360);
        fill(hue, 100, 100);  // 彩度と明度は最大
        rect(300 + i * 3, 50, 3, 100);
    }

    colorMode(RGB);
    fill(0);
    text("HSBモード（色相）", 450, 170);

    // 彩度のグラデーション
    colorMode(HSB, 360, 100, 100);
    for(let i = 0; i < 100; i++) {
        let sat = map(i, 0, 100, 0, 100);
        fill(200, sat, 100);  // 色相固定、明度最大
        rect(i * 3, 220, 3, 100);
    }

    colorMode(RGB);
    fill(0);
    text("彩度のグラデーション", 150, 340);

    // 明度のグラデーション
    colorMode(HSB, 360, 100, 100);
    for(let i = 0; i < 100; i++) {
        let bright = map(i, 0, 100, 0, 100);
        fill(200, 100, bright);  // 色相と彩度固定
        rect(300 + i * 3, 220, 3, 100);
    }

    colorMode(RGB);
    fill(0);
    text("明度のグラデーション", 450, 340);
}
```

## グラデーション効果

p5.jsには組み込みのグラデーション関数はありませんが、工夫次第で様々なグラデーション効果を作れます。

### サンプルコード8: 線形グラデーション

```javascript
function setup() {
    createCanvas(600, 400);

    // 横方向のグラデーション
    for(let x = 0; x < width; x++) {
        let inter = map(x, 0, width, 0, 1);
        let c = lerpColor(color(255, 0, 0), color(0, 0, 255), inter);
        stroke(c);
        line(x, 0, x, 150);
    }

    // 縦方向のグラデーション
    for(let y = 170; y < 320; y++) {
        let inter = map(y, 170, 320, 0, 1);
        let c = lerpColor(color(255, 255, 0), color(255, 0, 255), inter);
        stroke(c);
        line(0, y, width, y);
    }

    // 放射状グラデーション
    noStroke();
    let centerX = width/2;
    let centerY = 360;
    for(let r = 100; r > 0; r -= 2) {
        let inter = map(r, 0, 100, 0, 1);
        let c = lerpColor(color(255, 255, 255), color(0, 150, 255), inter);
        fill(c);
        circle(centerX, centerY, r * 2);
    }
}
```

### サンプルコード9: カラーパレット

```javascript
// カラーパレットを定義
let palette1 = ['#FF6B6B', '#4ECDC4', '#45B7D1', '#96CEB4', '#FECA57'];
let palette2 = ['#6C5CE7', '#A29BFE', '#FD79A8', '#FDCB6E', '#6C5CE7'];

function setup() {
    createCanvas(600, 400);
    background(240);
    noStroke();

    // パレット1を表示
    for(let i = 0; i < palette1.length; i++) {
        fill(palette1[i]);
        rect(50 + i * 100, 50, 80, 80);
    }

    fill(0);
    text("カラーパレット1", 50, 150);

    // パレット2を表示
    for(let i = 0; i < palette2.length; i++) {
        fill(palette2[i]);
        rect(50 + i * 100, 200, 80, 80);
    }

    fill(0);
    text("カラーパレット2", 50, 300);

    // ランダムに色を選んで模様を作る
    for(let i = 0; i < 20; i++) {
        fill(random(palette1));
        circle(random(50, 550), random(320, 380), random(10, 30));
    }
}
```

### サンプルコード10: インタラクティブカラーミキサー

```javascript
let redValue = 127;
let greenValue = 127;
let blueValue = 127;

function setup() {
    createCanvas(600, 500);
}

function draw() {
    background(240);

    // スライダーの描画と値の更新
    // 赤
    fill(255, 0, 0);
    rect(50, 50, 200, 30);
    fill(255);
    rect(50 + redValue * 200/255, 45, 10, 40);
    fill(0);
    text("R: " + redValue, 260, 70);

    // 緑
    fill(0, 255, 0);
    rect(50, 100, 200, 30);
    fill(255);
    rect(50 + greenValue * 200/255, 95, 10, 40);
    fill(0);
    text("G: " + greenValue, 260, 120);

    // 青
    fill(0, 0, 255);
    rect(50, 150, 200, 30);
    fill(255);
    rect(50 + blueValue * 200/255, 145, 10, 40);
    fill(0);
    text("B: " + blueValue, 260, 170);

    // 混合色を表示
    fill(redValue, greenValue, blueValue);
    rect(350, 50, 200, 130);

    // RGB値を表示
    fill(0);
    textAlign(CENTER);
    text(`RGB(${redValue}, ${greenValue}, ${blueValue})`, 450, 200);

    // 16進数カラーコードを表示
    let hex = "#" + hex(redValue, 2) + hex(greenValue, 2) + hex(blueValue, 2);
    text(hex, 450, 220);

    // 補色を表示
    fill(255 - redValue, 255 - greenValue, 255 - blueValue);
    rect(350, 250, 200, 130);
    fill(0);
    text("補色", 450, 400);

    // マウスでスライダーを操作
    if(mouseIsPressed) {
        if(mouseY > 45 && mouseY < 85) {
            // 赤スライダー
            redValue = constrain(map(mouseX, 50, 250, 0, 255), 0, 255);
        } else if(mouseY > 95 && mouseY < 135) {
            // 緑スライダー
            greenValue = constrain(map(mouseX, 50, 250, 0, 255), 0, 255);
        } else if(mouseY > 145 && mouseY < 185) {
            // 青スライダー
            blueValue = constrain(map(mouseX, 50, 250, 0, 255), 0, 255);
        }
    }

    // 使用方法
    fill(0);
    textAlign(LEFT);
    text("スライダーをドラッグして色を調整", 50, 450);
}
```

## color()関数とlerpColor()

### サンプルコード11: color()の使い方

```javascript
function setup() {
    createCanvas(600, 400);
    background(255);

    // color()で色を変数に保存
    let myRed = color(255, 0, 0);
    let myBlue = color(0, 0, 255);
    let myGreen = color(0, 255, 0);

    // 保存した色を使用
    fill(myRed);
    rect(50, 50, 100, 100);

    fill(myBlue);
    rect(200, 50, 100, 100);

    fill(myGreen);
    rect(350, 50, 100, 100);

    // 色の成分を取得
    let r = red(myRed);
    let g = green(myGreen);
    let b = blue(myBlue);

    fill(0);
    text("red: " + r, 70, 170);
    text("green: " + g, 220, 170);
    text("blue: " + b, 370, 170);

    // lerpColor()で色を補間
    for(let i = 0; i <= 10; i++) {
        let inter = i / 10;
        let c = lerpColor(myRed, myBlue, inter);
        fill(c);
        rect(50 + i * 40, 250, 35, 100);
    }

    fill(0);
    text("lerpColor()による色の補間", 200, 380);
}
```

## 練習問題

### 問題1: 虹を描く
7色の虹を円弧（arc）で描いてください。

### 問題2: 日の出グラデーション
空の色が暗い青から明るいオレンジへ変化する日の出のグラデーションを描いてください。

### 問題3: カラーホイール
HSBモードを使って、円形のカラーホイールを描いてください。

### 問題4: 透明度アニメーション
円の透明度が時間とともに変化するアニメーションを作成してください。

### 問題5: マウスカラーピッカー
マウスの位置によって背景色が変わるインタラクティブな作品を作成してください。

## 解答

### 解答1: 虹を描く

```javascript
function setup() {
    createCanvas(600, 400);
    background(135, 206, 235);  // 空色

    // 虹の色
    let rainbowColors = [
        color(255, 0, 0),     // 赤
        color(255, 127, 0),   // オレンジ
        color(255, 255, 0),   // 黄
        color(0, 255, 0),     // 緑
        color(0, 0, 255),     // 青
        color(75, 0, 130),    // 藍
        color(143, 0, 255)    // 紫
    ];

    // 虹を描画
    noFill();
    strokeWeight(15);

    for(let i = 0; i < rainbowColors.length; i++) {
        stroke(rainbowColors[i]);
        // 外側から内側へ
        let radius = 250 - i * 20;
        arc(width/2, height, radius * 2, radius * 2, PI, TWO_PI);
    }

    // 雲を追加
    fill(255);
    noStroke();
    // 左の雲
    circle(100, 350, 60);
    circle(140, 350, 80);
    circle(180, 350, 60);
    // 右の雲
    circle(420, 350, 60);
    circle(460, 350, 80);
    circle(500, 350, 60);
}
```

### 解答2: 日の出グラデーション

```javascript
function setup() {
    createCanvas(600, 400);

    // 空のグラデーション
    for(let y = 0; y < height; y++) {
        let inter = map(y, 0, height, 0, 1);
        // 暗い青からオレンジへ
        let c = lerpColor(
            color(25, 25, 112),    // 暗い青
            color(255, 140, 0),    // オレンジ
            inter
        );
        stroke(c);
        line(0, y, width, y);
    }

    // 太陽
    fill(255, 200, 0);
    noStroke();
    arc(width/2, height, 150, 150, PI, TWO_PI);

    // 太陽の光
    for(let i = 0; i < 20; i++) {
        let alpha = map(i, 0, 20, 100, 0);
        fill(255, 200, 0, alpha);
        arc(width/2, height, 150 + i * 10, 150 + i * 10, PI, TWO_PI);
    }
}
```

### 解答3: カラーホイール

```javascript
function setup() {
    createCanvas(400, 400);
    background(255);
    colorMode(HSB, 360, 100, 100);

    let centerX = width/2;
    let centerY = height/2;
    let maxRadius = 150;

    // カラーホイールを描画
    for(let angle = 0; angle < 360; angle++) {
        for(let r = 0; r < maxRadius; r++) {
            let x = centerX + cos(radians(angle)) * r;
            let y = centerY + sin(radians(angle)) * r;

            // 角度を色相に、半径を彩度にマップ
            let hue = angle;
            let saturation = map(r, 0, maxRadius, 0, 100);

            stroke(hue, saturation, 100);
            point(x, y);
        }
    }

    // 中心に白い円
    fill(0, 0, 100);
    noStroke();
    circle(centerX, centerY, 30);
}
```

### 解答4: 透明度アニメーション

```javascript
let alphaValue = 0;
let increasing = true;

function setup() {
    createCanvas(400, 400);
}

function draw() {
    background(50);

    // 透明度を変更
    if(increasing) {
        alphaValue += 2;
        if(alphaValue >= 255) {
            alphaValue = 255;
            increasing = false;
        }
    } else {
        alphaValue -= 2;
        if(alphaValue <= 0) {
            alphaValue = 0;
            increasing = true;
        }
    }

    // 透明度が変化する円
    fill(255, 100, 100, alphaValue);
    noStroke();
    circle(width/2, height/2, 200);

    // 透明度の値を表示
    fill(255);
    textAlign(CENTER);
    text("Alpha: " + alphaValue, width/2, height - 50);

    // 透明度バー
    stroke(255);
    strokeWeight(2);
    noFill();
    rect(100, height - 30, 200, 20);

    fill(255);
    noStroke();
    let barWidth = map(alphaValue, 0, 255, 0, 200);
    rect(100, height - 30, barWidth, 20);
}
```

### 解答5: マウスカラーピッカー

```javascript
function setup() {
    createCanvas(600, 400);
    colorMode(HSB, width, height, 100);
}

function draw() {
    // マウス位置を色相と彩度にマップ
    let h = mouseX;
    let s = mouseY;

    // 背景色を設定
    background(h, s, 100);

    // 情報表示用の背景
    colorMode(RGB);
    fill(255, 255, 255, 200);
    noStroke();
    rect(10, 10, 200, 80);

    // 情報テキスト
    fill(0);
    textAlign(LEFT);
    text("マウスを動かして色を選択", 20, 30);
    text("X → 色相", 20, 50);
    text("Y → 彩度", 20, 70);

    // 選択中の色を表示
    colorMode(HSB, width, height, 100);
    fill(h, s, 100);
    stroke(0);
    strokeWeight(2);
    rect(width - 110, 10, 100, 100);

    // RGB値を表示
    colorMode(RGB);
    let c = color(0);
    colorMode(HSB, width, height, 100);
    c = color(h, s, 100);
    colorMode(RGB);

    fill(0);
    textAlign(RIGHT);
    text("R: " + Math.round(red(c)), width - 15, 130);
    text("G: " + Math.round(green(c)), width - 15, 150);
    text("B: " + Math.round(blue(c)), width - 15, 170);
}
```

## まとめ

第3章では、色の扱い方について学びました：

- RGB色システムの理解
- fill()とstroke()による色の設定
- 透明度（アルファ値）の使用
- HSBカラーモードの活用
- グラデーション効果の作成
- color()関数とlerpColor()による色の操作

色を効果的に使うことで、作品により豊かな表現力を持たせることができます。次の章では、これらの知識を活かしてアニメーションを作成していきます。