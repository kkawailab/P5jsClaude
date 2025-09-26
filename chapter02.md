# 第2章: 図形の描画

## はじめに

この章では、p5.jsで様々な図形を描画する方法を学びます。座標系の理解から始め、基本的な図形の描画、そして複数の図形を組み合わせた作品作りまでを扱います。

## 座標系の理解

p5.jsの座標系は、数学で習う座標系とは少し異なります。

### 座標系の特徴

- **原点(0,0)**: キャンバスの左上角
- **X軸**: 右に向かって増加（→）
- **Y軸**: 下に向かって増加（↓）
- **単位**: ピクセル

### サンプルコード1: 座標系の可視化

```javascript
function setup() {
    // 500x400のキャンバスを作成
    createCanvas(500, 400);
    background(255);

    // 軸を描画
    strokeWeight(2);
    stroke(0);

    // X軸（赤）
    stroke(255, 0, 0);
    line(0, 50, width, 50);  // 水平線
    // 矢印
    line(width, 50, width-10, 45);
    line(width, 50, width-10, 55);

    // Y軸（青）
    stroke(0, 0, 255);
    line(50, 0, 50, height);  // 垂直線
    // 矢印
    line(50, height, 45, height-10);
    line(50, height, 55, height-10);

    // ラベル
    fill(0);
    noStroke();
    textSize(16);
    text("X軸 →", width-60, 40);
    text("Y軸 ↓", 10, height-10);
    text("(0,0)", 10, 20);

    // グリッド点を描画
    stroke(0);
    strokeWeight(1);
    for(let x = 100; x <= 400; x += 100) {
        for(let y = 100; y <= 300; y += 100) {
            point(x, y);
            // 座標をテキストで表示
            noStroke();
            text(`(${x},${y})`, x+5, y);
            stroke(0);
        }
    }
}
```

## 基本図形の描画

p5.jsには、様々な図形を描画するための関数が用意されています。

### 点（point）

```javascript
function setup() {
    createCanvas(400, 300);
    background(255);

    // 点の太さを設定
    strokeWeight(5);

    // 黒い点
    stroke(0);
    point(100, 100);

    // 赤い点
    stroke(255, 0, 0);
    strokeWeight(10);
    point(200, 100);

    // 青い点の集合でパターンを作る
    stroke(0, 0, 255);
    strokeWeight(3);
    for(let i = 0; i < 10; i++) {
        point(100 + i * 20, 200);
    }
}
```

### 線（line）

```javascript
function setup() {
    createCanvas(500, 400);
    background(240);

    // 基本的な線
    strokeWeight(2);
    stroke(0);
    // line(始点X, 始点Y, 終点X, 終点Y)
    line(50, 50, 200, 50);

    // 太い線
    strokeWeight(5);
    stroke(255, 0, 0);
    line(50, 100, 200, 150);

    // 点線風（複数の短い線）
    strokeWeight(2);
    stroke(0, 0, 255);
    for(let i = 0; i < 10; i++) {
        let x = 250 + i * 20;
        line(x, 50, x + 10, 50);
    }

    // 放射状の線
    stroke(0, 150, 0);
    strokeWeight(1);
    let centerX = 350;
    let centerY = 200;
    for(let angle = 0; angle < 360; angle += 30) {
        // 角度をラジアンに変換
        let radian = radians(angle);
        // 終点の座標を計算
        let x2 = centerX + cos(radian) * 50;
        let y2 = centerY + sin(radian) * 50;
        line(centerX, centerY, x2, y2);
    }
}
```

### 四角形（rect）

```javascript
function setup() {
    createCanvas(600, 400);
    background(255);

    // 基本的な四角形
    fill(200);
    stroke(0);
    strokeWeight(2);
    // rect(左上X, 左上Y, 幅, 高さ)
    rect(50, 50, 100, 80);

    // 塗りつぶしなしの四角形
    noFill();
    stroke(255, 0, 0);
    rect(200, 50, 100, 80);

    // 輪郭線なしの四角形
    fill(0, 0, 255, 100);  // 半透明の青
    noStroke();
    rect(350, 50, 100, 80);

    // 角丸の四角形
    fill(100, 200, 100);
    stroke(0);
    // rect(x, y, 幅, 高さ, 角の丸み)
    rect(50, 200, 100, 80, 20);

    // それぞれの角に異なる丸みを設定
    fill(255, 200, 100);
    // rect(x, y, 幅, 高さ, 左上, 右上, 右下, 左下)
    rect(200, 200, 100, 80, 0, 30, 30, 0);

    // 正方形を描く関数もある
    fill(200, 100, 255);
    // square(左上X, 左上Y, サイズ)
    square(350, 200, 80);
}
```

### 円と楕円（circle, ellipse）

```javascript
function setup() {
    createCanvas(600, 400);
    background(240);

    // 基本的な円
    fill(255, 100, 100);
    stroke(0);
    strokeWeight(2);
    // circle(中心X, 中心Y, 直径)
    circle(100, 100, 80);

    // 楕円
    fill(100, 255, 100);
    // ellipse(中心X, 中心Y, 幅, 高さ)
    ellipse(250, 100, 120, 80);

    // 輪郭線だけの円
    noFill();
    stroke(0, 0, 255);
    strokeWeight(4);
    circle(400, 100, 80);

    // グラデーション風の同心円
    noStroke();
    for(let i = 5; i > 0; i--) {
        // 外側から内側へ描画
        let gray = map(i, 0, 5, 255, 0);
        fill(gray);
        circle(100, 250, i * 30);
    }

    // 重なり合う半透明の円
    fill(255, 0, 0, 100);
    circle(250, 250, 80);
    fill(0, 255, 0, 100);
    circle(280, 250, 80);
    fill(0, 0, 255, 100);
    circle(265, 280, 80);
}
```

### 三角形（triangle）

```javascript
function setup() {
    createCanvas(500, 400);
    background(255);

    // 基本的な三角形
    fill(200);
    stroke(0);
    strokeWeight(2);
    // triangle(x1, y1, x2, y2, x3, y3)
    triangle(100, 150, 50, 250, 150, 250);

    // 直角三角形
    fill(255, 200, 100);
    triangle(200, 150, 200, 250, 300, 250);

    // 正三角形（計算して頂点を決定）
    fill(100, 200, 255);
    let centerX = 400;
    let centerY = 200;
    let size = 60;
    // 正三角形の3つの頂点を計算
    let x1 = centerX + cos(radians(-90)) * size;
    let y1 = centerY + sin(radians(-90)) * size;
    let x2 = centerX + cos(radians(30)) * size;
    let y2 = centerY + sin(radians(30)) * size;
    let x3 = centerX + cos(radians(150)) * size;
    let y3 = centerY + sin(radians(150)) * size;
    triangle(x1, y1, x2, y2, x3, y3);
}
```

### 多角形（beginShape/endShape）

```javascript
function setup() {
    createCanvas(600, 400);
    background(240);

    // 五角形
    fill(255, 200, 100);
    stroke(0);
    strokeWeight(2);
    beginShape();
    vertex(100, 100);  // 頂点1
    vertex(150, 120);  // 頂点2
    vertex(140, 170);  // 頂点3
    vertex(60, 170);   // 頂点4
    vertex(50, 120);   // 頂点5
    endShape(CLOSE);   // CLOSEで閉じた図形に

    // 星形
    fill(255, 255, 0);
    stroke(255, 150, 0);
    strokeWeight(3);
    push();  // 座標系を保存
    translate(300, 150);  // 座標系を移動
    beginShape();
    for(let i = 0; i < 10; i++) {
        let angle = TWO_PI / 10 * i;
        let radius = (i % 2 === 0) ? 60 : 30;
        let x = cos(angle) * radius;
        let y = sin(angle) * radius;
        vertex(x, y);
    }
    endShape(CLOSE);
    pop();  // 座標系を復元

    // 自由な形
    fill(150, 200, 255);
    noStroke();
    beginShape();
    vertex(400, 100);
    vertex(500, 80);
    vertex(550, 150);
    vertex(480, 200);
    vertex(420, 180);
    endShape(CLOSE);
}
```

### 円弧（arc）

```javascript
function setup() {
    createCanvas(600, 400);
    background(255);

    // 基本的な円弧
    fill(255, 200, 100);
    stroke(0);
    strokeWeight(2);
    // arc(中心X, 中心Y, 幅, 高さ, 開始角度, 終了角度)
    arc(100, 100, 80, 80, 0, PI);  // 半円

    // パックマン
    fill(255, 255, 0);
    arc(250, 100, 80, 80, radians(30), radians(330), PIE);

    // 扇形
    fill(200, 100, 255);
    arc(400, 100, 80, 80, 0, radians(120), PIE);

    // 弦で閉じる円弧
    fill(100, 255, 200);
    arc(100, 250, 100, 80, 0, PI + QUARTER_PI, CHORD);

    // 輪郭線のみの円弧
    noFill();
    stroke(255, 0, 0);
    strokeWeight(4);
    arc(250, 250, 80, 80, 0, HALF_PI);

    // 虹を描く
    noFill();
    strokeWeight(8);
    let colors = [
        [255, 0, 0],     // 赤
        [255, 127, 0],   // オレンジ
        [255, 255, 0],   // 黄
        [0, 255, 0],     // 緑
        [0, 0, 255],     // 青
        [75, 0, 130],    // 藍
        [143, 0, 255]    // 紫
    ];
    for(let i = 0; i < colors.length; i++) {
        stroke(colors[i]);
        arc(450, 300, 150 - i*10, 150 - i*10, PI, TWO_PI);
    }
}
```

## 図形のサイズと位置

### サンプルコード2: 動的なサイズ変更

```javascript
let sizeValue = 50;
let growing = true;

function setup() {
    createCanvas(500, 400);
}

function draw() {
    background(240);

    // サイズを変更
    if (growing) {
        sizeValue += 1;
        if (sizeValue > 150) {
            growing = false;
        }
    } else {
        sizeValue -= 1;
        if (sizeValue < 50) {
            growing = true;
        }
    }

    // 中央に可変サイズの円を描画
    fill(100, 150, 255);
    noStroke();
    circle(width/2, height/2, sizeValue);

    // サイズに連動して色も変化
    let colorValue = map(sizeValue, 50, 150, 0, 255);
    fill(255, colorValue, 0);
    square(100, 150, sizeValue/2);

    // 情報表示
    fill(0);
    textAlign(CENTER);
    text(`サイズ: ${sizeValue}`, width/2, 50);
}
```

### サンプルコード3: 図形の配置パターン

```javascript
function setup() {
    createCanvas(600, 600);
    background(255);
    noLoop();  // draw()を一度だけ実行

    // グリッドパターン
    for(let x = 50; x < width; x += 100) {
        for(let y = 50; y < height; y += 100) {
            // 位置に応じて色を変える
            let r = map(x, 0, width, 0, 255);
            let b = map(y, 0, height, 0, 255);
            fill(r, 100, b);
            noStroke();
            circle(x, y, 40);
        }
    }

    // 対角線上に四角形
    stroke(0);
    strokeWeight(2);
    for(let i = 0; i < 6; i++) {
        fill(255, 255, 255, 150);
        rect(i * 100, i * 100, 60, 60);
    }
}
```

## 複数の図形を組み合わせる

### サンプルコード4: 顔を描く

```javascript
function setup() {
    createCanvas(400, 400);
    background(200, 220, 255);

    // 顔の輪郭
    fill(255, 220, 180);  // 肌色
    stroke(0);
    strokeWeight(2);
    circle(200, 200, 200);

    // 左目
    fill(255);
    ellipse(170, 180, 40, 50);
    fill(50, 100, 200);  // 瞳の色
    circle(170, 180, 25);
    fill(0);  // 黒目
    circle(170, 180, 15);
    fill(255);  // ハイライト
    noStroke();
    circle(175, 175, 8);

    // 右目
    stroke(0);
    fill(255);
    ellipse(230, 180, 40, 50);
    fill(50, 100, 200);
    circle(230, 180, 25);
    fill(0);
    circle(230, 180, 15);
    fill(255);
    noStroke();
    circle(235, 175, 8);

    // 鼻
    stroke(0);
    strokeWeight(2);
    noFill();
    arc(200, 220, 30, 30, 0, PI);

    // 口
    fill(255, 100, 100);
    arc(200, 260, 80, 60, 0, PI, CHORD);

    // ほっぺ
    fill(255, 150, 150, 100);
    noStroke();
    circle(130, 220, 40);
    circle(270, 220, 40);

    // 髪の毛
    fill(100, 50, 0);
    arc(200, 150, 220, 180, PI, TWO_PI, CHORD);
}
```

### サンプルコード5: 家を描く

```javascript
function setup() {
    createCanvas(500, 400);
    background(135, 206, 235);  // 空色

    // 太陽
    fill(255, 255, 0);
    noStroke();
    circle(420, 60, 60);

    // 太陽の光線
    stroke(255, 255, 0);
    strokeWeight(3);
    for(let angle = 0; angle < 360; angle += 30) {
        let x1 = 420 + cos(radians(angle)) * 40;
        let y1 = 60 + sin(radians(angle)) * 40;
        let x2 = 420 + cos(radians(angle)) * 55;
        let y2 = 60 + sin(radians(angle)) * 55;
        line(x1, y1, x2, y2);
    }

    // 地面
    fill(100, 200, 100);
    noStroke();
    rect(0, 300, width, 100);

    // 家の本体
    fill(255, 200, 150);
    stroke(0);
    strokeWeight(2);
    rect(150, 180, 200, 150);

    // 屋根
    fill(200, 50, 50);
    triangle(130, 180, 250, 100, 370, 180);

    // ドア
    fill(150, 75, 0);
    rect(230, 250, 40, 80);
    // ドアノブ
    fill(255, 200, 0);
    circle(260, 290, 8);

    // 窓（左）
    fill(200, 230, 255);
    rect(170, 210, 40, 40);
    // 窓枠
    stroke(100, 50, 0);
    line(190, 210, 190, 250);
    line(170, 230, 210, 230);

    // 窓（右）
    fill(200, 230, 255);
    rect(290, 210, 40, 40);
    // 窓枠
    line(310, 210, 310, 250);
    line(290, 230, 330, 230);

    // 煙突
    fill(150, 75, 50);
    rect(320, 120, 30, 60);

    // 煙
    noStroke();
    fill(200, 200, 200, 150);
    for(let i = 0; i < 3; i++) {
        circle(335 + i*5, 100 - i*15, 20 + i*5);
    }
}
```

### サンプルコード6: インタラクティブな図形

```javascript
let shapes = [];  // 図形を保存する配列

function setup() {
    createCanvas(600, 400);
    background(255);

    // 説明テキスト
    fill(0);
    textAlign(CENTER);
    text("クリックで図形を追加", width/2, 20);
}

function draw() {
    background(255);

    // 説明テキスト
    fill(0);
    textAlign(CENTER);
    text("クリックで図形を追加", width/2, 20);

    // 保存された図形を描画
    for(let shape of shapes) {
        fill(shape.r, shape.g, shape.b, 150);
        noStroke();

        if(shape.type === 'circle') {
            circle(shape.x, shape.y, shape.size);
        } else if(shape.type === 'square') {
            square(shape.x - shape.size/2, shape.y - shape.size/2, shape.size);
        } else if(shape.type === 'triangle') {
            triangle(
                shape.x, shape.y - shape.size/2,
                shape.x - shape.size/2, shape.y + shape.size/2,
                shape.x + shape.size/2, shape.y + shape.size/2
            );
        }
    }

    // マウス位置にプレビュー表示
    fill(100, 100, 100, 100);
    noStroke();
    circle(mouseX, mouseY, 30);
}

// マウスがクリックされた時
function mousePressed() {
    // ランダムな図形を作成
    let newShape = {
        x: mouseX,
        y: mouseY,
        size: random(20, 60),
        type: random(['circle', 'square', 'triangle']),
        r: random(0, 255),
        g: random(0, 255),
        b: random(0, 255)
    };

    // 配列に追加
    shapes.push(newShape);

    // 図形が多すぎたら古いものを削除
    if(shapes.length > 20) {
        shapes.shift();  // 配列の最初の要素を削除
    }
}
```

## rectMode()とellipseMode()

図形の描画基準点を変更できます。

```javascript
function setup() {
    createCanvas(600, 400);
    background(255);

    // デフォルト: CORNER（左上が基準）
    fill(255, 100, 100, 150);
    rect(100, 100, 80, 60);

    // CENTER（中心が基準）
    rectMode(CENTER);
    fill(100, 255, 100, 150);
    rect(100, 100, 80, 60);

    // CORNERS（対角の2点を指定）
    rectMode(CORNERS);
    fill(100, 100, 255, 150);
    rect(300, 100, 400, 180);

    // 円のモード
    // デフォルト: CENTER
    fill(255, 200, 100, 150);
    ellipse(100, 300, 80, 60);

    // CORNER（左上が基準）
    ellipseMode(CORNER);
    fill(200, 100, 255, 150);
    ellipse(100, 300, 80, 60);

    // CORNERS（対角の2点を指定）
    ellipseMode(CORNERS);
    fill(100, 255, 200, 150);
    ellipse(300, 250, 400, 350);
}
```

## 練習問題

### 問題1: 信号機を描く
黒い長方形の中に、赤・黄・緑の3つの円を縦に並べて信号機を描いてください。

### 問題2: チェス盤を描く
8×8のチェス盤パターンを描いてください。黒と白の四角形を交互に配置します。

### 問題3: 雪だるまを描く
大中小3つの円を使って雪だるまを描き、目・鼻・ボタンを追加してください。

### 問題4: 時計の文字盤を描く
円形の時計の文字盤を描き、12個の数字または点を適切な位置に配置してください。

### 問題5: ロボットの顔を描く
四角形と円を組み合わせて、オリジナルのロボットの顔を描いてください。

## 解答

### 解答1: 信号機を描く

```javascript
function setup() {
    createCanvas(400, 500);
    background(200);

    // 信号機の本体（黒い長方形）
    fill(30);
    stroke(0);
    strokeWeight(3);
    rect(150, 50, 100, 280, 10);  // 角丸

    // 赤信号
    fill(255, 0, 0);
    circle(200, 110, 60);

    // 黄信号
    fill(255, 255, 0);
    circle(200, 190, 60);

    // 緑信号
    fill(0, 255, 0);
    circle(200, 270, 60);

    // ポール
    fill(100);
    rect(190, 330, 20, 150);
}
```

### 解答2: チェス盤を描く

```javascript
function setup() {
    createCanvas(400, 400);
    background(255);

    let cellSize = 50;  // 1マスのサイズ

    // 8x8のグリッドを作成
    for(let row = 0; row < 8; row++) {
        for(let col = 0; col < 8; col++) {
            // 行と列の合計が偶数なら白、奇数なら黒
            if((row + col) % 2 === 0) {
                fill(255);  // 白
            } else {
                fill(0);    // 黒
            }

            // 四角形を描画
            noStroke();
            rect(col * cellSize, row * cellSize, cellSize, cellSize);
        }
    }

    // 枠線を追加
    stroke(0);
    strokeWeight(3);
    noFill();
    rect(0, 0, 400, 400);
}
```

### 解答3: 雪だるまを描く

```javascript
function setup() {
    createCanvas(400, 500);
    background(135, 206, 235);  // 空色

    // 雪（地面）
    fill(255);
    noStroke();
    rect(0, 400, width, 100);

    // 雪だるまの体（下）
    fill(255);
    stroke(0);
    strokeWeight(2);
    circle(200, 350, 120);

    // 雪だるまの体（中）
    circle(200, 270, 90);

    // 雪だるまの頭
    circle(200, 200, 60);

    // 目（左）
    fill(0);
    circle(190, 195, 8);

    // 目（右）
    circle(210, 195, 8);

    // 鼻（にんじん）
    fill(255, 100, 0);
    triangle(200, 200, 200, 210, 180, 205);

    // ボタン
    fill(0);
    circle(200, 260, 8);
    circle(200, 280, 8);
    circle(200, 300, 8);

    // 腕（左）
    stroke(101, 67, 33);  // 茶色
    strokeWeight(5);
    line(155, 270, 120, 250);

    // 腕（右）
    line(245, 270, 280, 250);

    // 帽子
    fill(0);
    noStroke();
    rect(170, 165, 60, 10);  // つば
    rect(180, 140, 40, 30);  // 本体
}
```

### 解答4: 時計の文字盤を描く

```javascript
function setup() {
    createCanvas(400, 400);
    background(255);

    let centerX = 200;
    let centerY = 200;
    let radius = 150;

    // 時計の外枠
    fill(255);
    stroke(0);
    strokeWeight(4);
    circle(centerX, centerY, radius * 2);

    // 時間の数字または点
    for(let hour = 1; hour <= 12; hour++) {
        // 角度を計算（12時が上になるように-90度）
        let angle = radians(hour * 30 - 90);

        // 数字の位置を計算
        let x = centerX + cos(angle) * (radius - 30);
        let y = centerY + sin(angle) * (radius - 30);

        // 数字を描画
        fill(0);
        noStroke();
        textAlign(CENTER, CENTER);
        textSize(20);
        text(hour, x, y);

        // 目盛りを描画
        stroke(0);
        strokeWeight(2);
        let x1 = centerX + cos(angle) * (radius - 10);
        let y1 = centerY + sin(angle) * (radius - 10);
        let x2 = centerX + cos(angle) * (radius - 20);
        let y2 = centerY + sin(angle) * (radius - 20);
        line(x1, y1, x2, y2);
    }

    // 中心点
    fill(0);
    noStroke();
    circle(centerX, centerY, 10);

    // 時針（短い針）
    stroke(0);
    strokeWeight(6);
    let hourAngle = radians(90);  // 3時の位置
    line(centerX, centerY,
         centerX + cos(hourAngle) * 60,
         centerY + sin(hourAngle) * 60);

    // 分針（長い針）
    strokeWeight(4);
    let minuteAngle = radians(-90);  // 12時の位置
    line(centerX, centerY,
         centerX + cos(minuteAngle) * 90,
         centerY + sin(minuteAngle) * 90);
}
```

### 解答5: ロボットの顔を描く

```javascript
function setup() {
    createCanvas(400, 400);
    background(100, 100, 120);

    // ロボットの頭（外枠）
    fill(180);
    stroke(0);
    strokeWeight(3);
    rect(100, 80, 200, 200, 20);

    // アンテナ
    strokeWeight(4);
    line(200, 80, 200, 40);
    fill(255, 0, 0);
    noStroke();
    circle(200, 40, 20);

    // 目の背景
    fill(50);
    stroke(0);
    strokeWeight(2);
    rect(130, 120, 60, 60);
    rect(210, 120, 60, 60);

    // 目（LED風）
    fill(0, 255, 255);
    noStroke();
    for(let i = 0; i < 3; i++) {
        for(let j = 0; j < 3; j++) {
            circle(145 + i*15, 135 + j*15, 8);
            circle(225 + i*15, 135 + j*15, 8);
        }
    }

    // 鼻（センサー）
    fill(100);
    stroke(0);
    triangle(200, 190, 185, 210, 215, 210);

    // 口（スピーカーグリル）
    fill(60);
    rect(150, 230, 100, 30);
    // グリルの線
    stroke(30);
    for(let i = 0; i < 8; i++) {
        line(155 + i*12, 235, 155 + i*12, 255);
    }

    // ボルト（装飾）
    fill(150);
    noStroke();
    circle(90, 100, 15);
    circle(310, 100, 15);
    circle(90, 260, 15);
    circle(310, 260, 15);
}
```

## まとめ

第2章では、p5.jsの図形描画について学びました：

- 座標系の仕組みと使い方
- 基本図形（点、線、円、四角形、三角形など）の描画方法
- 複数の図形を組み合わせた作品作り
- rectMode()とellipseMode()による描画基準点の変更
- インタラクティブな図形描画

これらの知識を使って、様々な絵や模様を描けるようになりました。次の章では、色の使い方についてより詳しく学んでいきます。