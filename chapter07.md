# 第7章: 繰り返し処理（ループ）

## はじめに

この章では、プログラミングの重要な概念である繰り返し処理（ループ）について学びます。for文、while文、ネストされたループを使って、効率的にパターンを生成する方法を習得します。

## for文の基本

### for文の構文

```javascript
for (初期化; 条件; 更新) {
    // 繰り返し実行する処理
}
```

### サンプルコード1: for文の基本

```javascript
function setup() {
    createCanvas(600, 400);
    background(255);

    // 基本的なfor文
    for (let i = 0; i < 10; i++) {
        // iは0から9まで変化
        let x = 50 + i * 50;
        let y = 100;

        fill(i * 25, 100, 200);  // 色を徐々に変化
        circle(x, y, 40);

        fill(0);
        textAlign(CENTER);
        text(i, x, y + 60);
    }

    // 逆順のループ
    for (let i = 9; i >= 0; i--) {
        let x = 50 + (9 - i) * 50;
        let y = 250;

        fill(200, 100, i * 25);
        square(x - 20, y - 20, 40);

        fill(0);
        text(i, x, y + 40);
    }

    // 2ずつ増加するループ
    let count = 0;
    for (let i = 0; i < 20; i += 2) {
        let x = 50 + count * 50;
        let y = 350;

        fill(100, 200, 100);
        triangle(x, y - 15, x - 15, y + 15, x + 15, y + 15);

        fill(0);
        text(i, x, y + 35);
        count++;
    }
}
```

### サンプルコード2: for文でパターンを描く

```javascript
function setup() {
    createCanvas(600, 600);
    background(240);

    // 横線のパターン
    stroke(100);
    strokeWeight(1);
    for (let y = 20; y < height; y += 20) {
        line(0, y, width, y);
    }

    // 縦線のパターン
    stroke(150);
    for (let x = 20; x < width; x += 20) {
        line(x, 0, x, height);
    }

    // 円のグラデーション
    noStroke();
    for (let i = 0; i < 50; i++) {
        let alpha = map(i, 0, 50, 255, 0);
        fill(255, 100, 100, alpha);
        circle(300, 300, 400 - i * 8);
    }

    // 放射状のライン
    stroke(0, 100);
    strokeWeight(2);
    for (let angle = 0; angle < 360; angle += 15) {
        let radian = radians(angle);
        let x1 = 300 + cos(radian) * 50;
        let y1 = 300 + sin(radian) * 50;
        let x2 = 300 + cos(radian) * 150;
        let y2 = 300 + sin(radian) * 150;
        line(x1, y1, x2, y2);
    }
}
```

## while文の使い方

### サンプルコード3: while文の基本

```javascript
let particles = [];
let maxParticles = 100;

function setup() {
    createCanvas(600, 400);

    // while文で初期パーティクルを作成
    let count = 0;
    while (count < 20) {
        particles.push({
            x: random(width),
            y: random(height),
            size: random(5, 20),
            speedX: random(-2, 2),
            speedY: random(-2, 2),
            color: color(random(255), random(255), random(255), 150)
        });
        count++;
    }
}

function draw() {
    background(240, 240, 255);

    // パーティクルを更新・描画
    let i = 0;
    while (i < particles.length) {
        let p = particles[i];

        // 位置を更新
        p.x += p.speedX;
        p.y += p.speedY;

        // 画面端で跳ね返り
        if (p.x < 0 || p.x > width) {
            p.speedX *= -1;
        }
        if (p.y < 0 || p.y > height) {
            p.speedY *= -1;
        }

        // パーティクルを描画
        fill(p.color);
        noStroke();
        circle(p.x, p.y, p.size);

        i++;
    }

    // 新しいパーティクルを追加（条件を満たす間）
    while (particles.length < maxParticles && random(1) < 0.1) {
        particles.push({
            x: mouseX,
            y: mouseY,
            size: random(5, 20),
            speedX: random(-3, 3),
            speedY: random(-3, 3),
            color: color(random(255), random(255), random(255), 150)
        });
    }

    // 古いパーティクルを削除
    while (particles.length > maxParticles) {
        particles.shift();
    }

    // 情報表示
    fill(0);
    text("パーティクル数: " + particles.length, 10, 20);
}
```

### サンプルコード4: do-while文

```javascript
let randomWalker = {x: 300, y: 200};
let path = [];

function setup() {
    createCanvas(600, 400);
    background(255);
}

function draw() {
    // 半透明の白で軌跡を薄くする
    fill(255, 10);
    noStroke();
    rect(0, 0, width, height);

    // do-while文を使って一定距離移動するまで繰り返す
    let startX = randomWalker.x;
    let startY = randomWalker.y;
    let distance = 0;

    do {
        // ランダムな方向に移動
        let direction = floor(random(4));
        switch(direction) {
            case 0: randomWalker.x += 2; break;
            case 1: randomWalker.x -= 2; break;
            case 2: randomWalker.y += 2; break;
            case 3: randomWalker.y -= 2; break;
        }

        // 画面内に制限
        randomWalker.x = constrain(randomWalker.x, 0, width);
        randomWalker.y = constrain(randomWalker.y, 0, height);

        // 移動距離を計算
        distance = dist(startX, startY, randomWalker.x, randomWalker.y);

    } while (distance < 10);  // 10ピクセル以上移動するまで続ける

    // 軌跡を描画
    stroke(0, 100);
    strokeWeight(2);
    line(startX, startY, randomWalker.x, randomWalker.y);

    // 現在位置を強調
    fill(255, 0, 0);
    noStroke();
    circle(randomWalker.x, randomWalker.y, 10);

    // パスを記録
    path.push({x: randomWalker.x, y: randomWalker.y});
    if (path.length > 100) {
        path.shift();
    }

    // パスを描画
    noFill();
    stroke(0, 0, 255, 100);
    strokeWeight(1);
    beginShape();
    for (let point of path) {
        vertex(point.x, point.y);
    }
    endShape();
}
```

## ネストされたループ

### サンプルコード5: 2重ループでグリッドパターン

```javascript
function setup() {
    createCanvas(600, 600);
    background(255);

    // 2重ループでグリッドを作成
    for (let row = 0; row < 10; row++) {
        for (let col = 0; col < 10; col++) {
            let x = 60 + col * 50;
            let y = 60 + row * 50;

            // 位置に基づいて色を変える
            let r = map(row, 0, 9, 0, 255);
            let b = map(col, 0, 9, 0, 255);
            fill(r, 100, b);

            // 偶数・奇数で形を変える
            if ((row + col) % 2 === 0) {
                noStroke();
                circle(x, y, 40);
            } else {
                stroke(0);
                strokeWeight(2);
                square(x - 20, y - 20, 40);
            }

            // 座標を表示
            fill(255);
            noStroke();
            textAlign(CENTER, CENTER);
            textSize(10);
            text(row + "," + col, x, y);
        }
    }
}
```

### サンプルコード6: 3重ループでRGBカラーパレット

```javascript
function setup() {
    createCanvas(600, 400);
    background(0);

    // 3重ループでRGBの組み合わせを表示
    let cellSize = 10;
    let steps = 8;

    for (let r = 0; r < steps; r++) {
        for (let g = 0; g < steps; g++) {
            for (let b = 0; b < steps; b++) {
                // RGB値を計算
                let red = map(r, 0, steps - 1, 0, 255);
                let green = map(g, 0, steps - 1, 0, 255);
                let blue = map(b, 0, steps - 1, 0, 255);

                fill(red, green, blue);
                noStroke();

                // 位置を計算（立方体を平面に展開）
                let x = (b + g * steps) * cellSize;
                let y = r * cellSize;

                rect(x, y, cellSize, cellSize);
            }
        }
    }

    // タイトル
    fill(255);
    textAlign(CENTER);
    text("RGBカラーキューブ（平面展開）", width/2, height - 20);
}
```

## パターンの生成

### サンプルコード7: フラクタルパターン

```javascript
function setup() {
    createCanvas(600, 600);
    background(255);

    // シェルピンスキーの三角形風パターン
    drawSierpinski(width/2, 100, 400, 5);
}

function drawSierpinski(x, y, size, level) {
    if (level === 0) {
        // 最小レベルでは三角形を描画
        fill(random(100, 255), random(100, 255), random(100, 255), 150);
        noStroke();
        triangle(
            x, y,
            x - size/2, y + size * 0.866,
            x + size/2, y + size * 0.866
        );
    } else {
        // 再帰的に小さい三角形を描画
        let newSize = size / 2;

        // 上の三角形
        drawSierpinski(x, y, newSize, level - 1);

        // 左下の三角形
        drawSierpinski(x - newSize/2, y + newSize * 0.866, newSize, level - 1);

        // 右下の三角形
        drawSierpinski(x + newSize/2, y + newSize * 0.866, newSize, level - 1);
    }
}
```

### サンプルコード8: 螺旋パターン

```javascript
let angle = 0;

function setup() {
    createCanvas(600, 600);
    background(0);
}

function draw() {
    // 中心から外側へ螺旋を描く
    translate(width/2, height/2);

    let radius = 0;
    let maxRadius = 250;

    // 螺旋を描画
    stroke(255, 100);
    strokeWeight(2);
    noFill();

    beginShape();
    for (let i = 0; i < 500; i++) {
        let theta = i * 0.1;
        radius = i * 0.5;

        if (radius > maxRadius) break;

        let x = cos(theta + angle) * radius;
        let y = sin(theta + angle) * radius;

        vertex(x, y);

        // 装飾の円を追加
        if (i % 10 === 0) {
            fill(255, 100, 100, 100);
            noStroke();
            circle(x, y, 10);
            stroke(255, 100);
            noFill();
        }
    }
    endShape();

    angle += 0.01;

    // フェード効果
    resetMatrix();
    fill(0, 5);
    noStroke();
    rect(0, 0, width, height);
}
```

## break文とcontinue文

### サンプルコード9: breakとcontinueの使用

```javascript
let searchTarget = 7;
let numbers = [];
let foundIndex = -1;

function setup() {
    createCanvas(600, 400);

    // ランダムな数値配列を生成
    for (let i = 0; i < 20; i++) {
        numbers.push(floor(random(0, 10)));
    }
}

function draw() {
    background(240);

    // break文の例：ターゲットを見つけたら検索を停止
    foundIndex = -1;
    for (let i = 0; i < numbers.length; i++) {
        if (numbers[i] === searchTarget) {
            foundIndex = i;
            break;  // ループを抜ける
        }
    }

    // 数値配列を表示
    for (let i = 0; i < numbers.length; i++) {
        let x = 30 + i * 28;
        let y = 100;

        // 見つかった要素を強調
        if (i === foundIndex) {
            fill(255, 0, 0);
            rect(x - 15, y - 15, 30, 30);
        }

        fill(255);
        stroke(0);
        rect(x - 10, y - 10, 20, 20);

        fill(0);
        noStroke();
        textAlign(CENTER, CENTER);
        text(numbers[i], x, y);
    }

    // continue文の例：偶数をスキップして奇数のみ処理
    let oddSum = 0;
    let oddCount = 0;
    let yPos = 200;

    for (let i = 0; i < 10; i++) {
        if (i % 2 === 0) {
            continue;  // 偶数はスキップ
        }

        // 奇数のみ処理
        oddSum += i;
        oddCount++;

        // 奇数を表示
        fill(100, 150, 255);
        circle(50 + oddCount * 60, yPos, 40);
        fill(255);
        text(i, 50 + oddCount * 60, yPos);
    }

    // 情報表示
    fill(0);
    textAlign(LEFT);
    text("検索対象: " + searchTarget, 30, 50);
    if (foundIndex >= 0) {
        text("見つかった位置: " + foundIndex, 30, 70);
    } else {
        text("見つかりませんでした", 30, 70);
    }

    text("奇数の合計: " + oddSum, 30, 250);
    text("マウスクリックで配列を再生成", 30, 350);
}

function mousePressed() {
    // 新しい配列を生成
    numbers = [];
    for (let i = 0; i < 20; i++) {
        numbers.push(floor(random(0, 10)));
    }
    searchTarget = floor(random(0, 10));
}
```

## 無限ループと制御

### サンプルコード10: アニメーションループ

```javascript
let particles = [];
let emitters = [];

function setup() {
    createCanvas(600, 400);

    // エミッターを作成
    emitters.push({x: 100, y: 200, active: true});
    emitters.push({x: 300, y: 200, active: true});
    emitters.push({x: 500, y: 200, active: true});
}

function draw() {
    background(0, 20);

    // エミッターごとにパーティクルを生成
    for (let emitter of emitters) {
        if (!emitter.active) continue;

        // 無限ループを防ぐためカウンタを使用
        let count = 0;
        while (count < 3 && random(1) < 0.8) {
            particles.push({
                x: emitter.x,
                y: emitter.y,
                vx: random(-2, 2),
                vy: random(-5, -1),
                life: 255,
                color: color(random(200, 255), random(100, 200), random(0, 100))
            });
            count++;
        }
    }

    // パーティクルを更新（逆順ループで削除を安全に）
    for (let i = particles.length - 1; i >= 0; i--) {
        let p = particles[i];

        // 物理演算
        p.vy += 0.1;  // 重力
        p.x += p.vx;
        p.y += p.vy;
        p.life -= 3;

        // パーティクルを描画
        fill(red(p.color), green(p.color), blue(p.color), p.life);
        noStroke();
        circle(p.x, p.y, map(p.life, 0, 255, 2, 10));

        // 寿命が尽きたら削除
        if (p.life <= 0) {
            particles.splice(i, 1);
        }
    }

    // エミッターを描画
    for (let emitter of emitters) {
        if (emitter.active) {
            fill(255, 100, 0);
            circle(emitter.x, emitter.y, 20);
        }
    }

    // 情報表示
    fill(255);
    text("パーティクル数: " + particles.length, 10, 20);
    text("クリックでエミッター切り替え", 10, 40);
}

function mousePressed() {
    // 最も近いエミッターをオン/オフ
    let closestEmitter = null;
    let minDist = Infinity;

    for (let emitter of emitters) {
        let d = dist(mouseX, mouseY, emitter.x, emitter.y);
        if (d < minDist) {
            minDist = d;
            closestEmitter = emitter;
        }
    }

    if (closestEmitter && minDist < 50) {
        closestEmitter.active = !closestEmitter.active;
    }
}
```

## 練習問題

### 問題1: 掛け算九九の表
for文を使って、1から9までの掛け算九九の表を表示してください。

### 問題2: 素数判定
1から100までの数値から素数を見つけて表示してください。

### 問題3: フィボナッチ数列
フィボナッチ数列を生成し、視覚的に表現してください。

### 問題4: バブルソート
ランダムな配列をバブルソートアルゴリズムで並べ替える様子をアニメーション表示してください。

### 問題5: マンデルブロ集合
ネストしたループを使ってマンデルブロ集合の簡易版を描画してください。

## 解答

### 解答1: 掛け算九九の表

```javascript
function setup() {
    createCanvas(600, 600);
    background(255);

    // 表のヘッダー
    fill(100);
    rect(0, 0, 60, 60);

    // 列ヘッダー（1-9）
    for (let i = 1; i <= 9; i++) {
        fill(200);
        rect(i * 60, 0, 60, 60);
        fill(0);
        textAlign(CENTER, CENTER);
        textSize(20);
        text(i, i * 60 + 30, 30);
    }

    // 行ヘッダー（1-9）
    for (let i = 1; i <= 9; i++) {
        fill(200);
        rect(0, i * 60, 60, 60);
        fill(0);
        text(i, 30, i * 60 + 30);
    }

    // 九九の計算結果
    for (let row = 1; row <= 9; row++) {
        for (let col = 1; col <= 9; col++) {
            let result = row * col;
            let x = col * 60;
            let y = row * 60;

            // 背景色を結果に応じて変える
            let brightness = map(result, 1, 81, 255, 100);
            fill(brightness, brightness + 50, brightness + 100);
            rect(x, y, 60, 60);

            // 結果を表示
            fill(0);
            textSize(18);
            text(result, x + 30, y + 30);
        }
    }

    // タイトル
    fill(0);
    textAlign(LEFT);
    textSize(24);
    text("掛け算九九表", 10, 590);
}
```

### 解答2: 素数判定

```javascript
let primes = [];

function setup() {
    createCanvas(600, 600);
    background(255);

    // 素数を見つける
    for (let num = 2; num <= 100; num++) {
        let isPrime = true;

        // 2からnum-1までで割り切れるか確認
        for (let i = 2; i <= sqrt(num); i++) {
            if (num % i === 0) {
                isPrime = false;
                break;
            }
        }

        if (isPrime) {
            primes.push(num);
        }
    }

    // 10×10のグリッドで数値を表示
    let index = 1;
    for (let row = 0; row < 10; row++) {
        for (let col = 0; col < 10; col++) {
            let x = 60 + col * 50;
            let y = 60 + row * 50;
            let num = index;

            // 素数かどうかチェック
            let isPrime = primes.includes(num);

            // 背景色
            if (isPrime) {
                fill(255, 100, 100);
            } else {
                fill(230);
            }
            stroke(0);
            rect(x - 20, y - 20, 40, 40);

            // 数値
            fill(isPrime ? 255 : 0);
            noStroke();
            textAlign(CENTER, CENTER);
            text(num, x, y);

            index++;
        }
    }

    // 素数の情報
    fill(0);
    textAlign(LEFT);
    text("1から100までの素数（赤色）", 10, 30);
    text("素数の個数: " + primes.length, 10, 580);
}
```

### 解答3: フィボナッチ数列

```javascript
let fibonacci = [1, 1];
let maxTerms = 15;

function setup() {
    createCanvas(800, 600);

    // フィボナッチ数列を生成
    while (fibonacci.length < maxTerms) {
        let len = fibonacci.length;
        let next = fibonacci[len - 1] + fibonacci[len - 2];
        fibonacci.push(next);
    }

    background(255);

    // フィボナッチ螺旋を描画
    translate(width/2 - 100, height/2);
    let x = 0;
    let y = 0;
    let direction = 0;  // 0:右, 1:下, 2:左, 3:上

    for (let i = 0; i < fibonacci.length; i++) {
        let size = fibonacci[i] * 2;

        // 正方形を描画
        stroke(0);
        strokeWeight(1);
        fill(255, 255 - i * 15, 100 + i * 10, 100);
        rect(x, y, size, size);

        // 数値を表示
        fill(0);
        noStroke();
        textAlign(CENTER, CENTER);
        text(fibonacci[i], x + size/2, y + size/2);

        // 次の位置を計算
        switch(direction % 4) {
            case 0:  // 右
                x += size;
                break;
            case 1:  // 下
                y += size;
                break;
            case 2:  // 左
                x -= fibonacci[i + 1] * 2;
                break;
            case 3:  // 上
                y -= fibonacci[i + 1] * 2;
                break;
        }
        direction++;
    }

    // 数列を表示
    resetMatrix();
    fill(0);
    textAlign(LEFT);
    text("フィボナッチ数列:", 10, height - 40);
    text(fibonacci.join(", "), 10, height - 20);
}
```

### 解答4: バブルソート

```javascript
let array = [];
let arraySize = 20;
let i = 0;
let j = 0;
let sorting = false;
let comparisons = 0;
let swaps = 0;

function setup() {
    createCanvas(600, 400);
    resetArray();
}

function resetArray() {
    array = [];
    for (let k = 0; k < arraySize; k++) {
        array.push(random(10, 350));
    }
    i = 0;
    j = 0;
    sorting = false;
    comparisons = 0;
    swaps = 0;
}

function draw() {
    background(240);

    // バブルソートのステップ実行
    if (sorting && frameCount % 5 === 0) {
        if (i < array.length - 1) {
            if (j < array.length - i - 1) {
                comparisons++;

                // 隣接要素を比較
                if (array[j] > array[j + 1]) {
                    // 交換
                    let temp = array[j];
                    array[j] = array[j + 1];
                    array[j + 1] = temp;
                    swaps++;
                }
                j++;
            } else {
                j = 0;
                i++;
            }
        } else {
            sorting = false;
        }
    }

    // 配列を視覚化
    for (let k = 0; k < array.length; k++) {
        let x = 50 + k * 25;
        let h = array[k];

        // 現在比較中の要素を強調
        if (sorting && k === j) {
            fill(255, 0, 0);
        } else if (sorting && k === j + 1) {
            fill(0, 0, 255);
        } else if (k >= array.length - i) {
            fill(0, 255, 0);  // ソート済み
        } else {
            fill(150);
        }

        rect(x, height - 100 - h, 20, h);

        // 値を表示
        fill(0);
        textAlign(CENTER);
        textSize(10);
        text(floor(array[k]), x + 10, height - 80);
    }

    // 情報表示
    fill(0);
    textAlign(LEFT);
    textSize(16);
    text("バブルソート", 10, 30);
    text("比較回数: " + comparisons, 10, 50);
    text("交換回数: " + swaps, 10, 70);

    if (!sorting) {
        text("スペースキーでソート開始", 200, 30);
        text("Rキーで配列をリセット", 200, 50);
    }
}

function keyPressed() {
    if (key === ' ') {
        sorting = !sorting;
    } else if (key === 'r' || key === 'R') {
        resetArray();
    }
}
```

### 解答5: マンデルブロ集合

```javascript
function setup() {
    createCanvas(600, 600);
    pixelDensity(1);
    loadPixels();

    let maxIterations = 100;

    // 各ピクセルについて計算
    for (let px = 0; px < width; px++) {
        for (let py = 0; py < height; py++) {
            // ピクセル座標を複素平面にマップ
            let x0 = map(px, 0, width, -2.5, 1);
            let y0 = map(py, 0, height, -1.25, 1.25);

            let x = 0;
            let y = 0;
            let iteration = 0;

            // マンデルブロ集合の計算
            while (x * x + y * y < 4 && iteration < maxIterations) {
                let xtemp = x * x - y * y + x0;
                y = 2 * x * y + y0;
                x = xtemp;
                iteration++;
            }

            // 色を決定
            let bright = 0;
            if (iteration < maxIterations) {
                bright = map(iteration, 0, maxIterations, 0, 255);
            }

            // ピクセルの色を設定
            let index = (px + py * width) * 4;
            if (iteration === maxIterations) {
                pixels[index] = 0;
                pixels[index + 1] = 0;
                pixels[index + 2] = 0;
            } else {
                // グラデーションカラー
                pixels[index] = bright;
                pixels[index + 1] = bright * 0.5;
                pixels[index + 2] = bright * 0.8;
            }
            pixels[index + 3] = 255;
        }
    }

    updatePixels();

    // タイトル
    fill(255);
    textAlign(CENTER);
    textSize(20);
    text("マンデルブロ集合", width/2, height - 20);
}
```

## まとめ

第7章では、繰り返し処理について学びました：

- for文の基本的な使い方と応用
- while文とdo-while文による条件付きループ
- ネストされたループで複雑なパターンを生成
- break文とcontinue文によるループ制御
- 無限ループの防止と適切な制御
- 実用的なアルゴリズムの実装

ループを使いこなすことで、効率的に大量のデータを処理したり、複雑なパターンを生成したりできるようになります。次の章では、配列とオブジェクトについて学びます。