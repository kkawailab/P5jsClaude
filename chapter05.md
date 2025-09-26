# 第5章: インタラクション（マウス・キーボード）

## はじめに

この章では、ユーザーの入力に反応するインタラクティブな作品を作る方法を学びます。マウスの位置や状態の取得、マウスイベントの処理、キーボード入力の処理など、ユーザーとプログラムの対話を実現する技術を習得します。

## マウスの位置と状態の取得

### マウス関連の変数

p5.jsが提供する主なマウス関連の変数：

- `mouseX`: 現在のマウスのX座標
- `mouseY`: 現在のマウスのY座標
- `pmouseX`: 前フレームのマウスのX座標
- `pmouseY`: 前フレームのマウスのY座標
- `mouseIsPressed`: マウスボタンが押されているか

### サンプルコード1: マウス位置の追跡

```javascript
let trail = [];  // マウスの軌跡を保存

function setup() {
    createCanvas(600, 400);
    background(255);
}

function draw() {
    // 背景を半透明で塗る（軌跡効果）
    fill(255, 10);
    noStroke();
    rect(0, 0, width, height);

    // マウスの現在位置を表示
    fill(255, 0, 0);
    noStroke();
    circle(mouseX, mouseY, 20);

    // マウスの移動速度を計算
    let speed = dist(pmouseX, pmouseY, mouseX, mouseY);

    // 速度に応じて線の太さを変更
    stroke(0, 0, 255);
    strokeWeight(map(speed, 0, 50, 1, 10));
    line(pmouseX, pmouseY, mouseX, mouseY);

    // 情報表示
    fill(0);
    noStroke();
    textAlign(LEFT);
    text("マウス位置: (" + mouseX + ", " + mouseY + ")", 10, 20);
    text("移動速度: " + speed.toFixed(2), 10, 40);
    text("マウスボタン: " + (mouseIsPressed ? "押されている" : "離されている"), 10, 60);
}
```

### サンプルコード2: マウスボタンの状態

```javascript
function setup() {
    createCanvas(600, 400);
}

function draw() {
    background(240);

    // マウスボタンの状態で背景色を変更
    if (mouseIsPressed) {
        // ボタンの種類で色を変える
        if (mouseButton === LEFT) {
            background(255, 200, 200);
        } else if (mouseButton === RIGHT) {
            background(200, 200, 255);
        } else if (mouseButton === CENTER) {
            background(200, 255, 200);
        }
    }

    // マウス位置に円を描画
    fill(100);
    noStroke();
    if (mouseIsPressed) {
        // 押されている時は大きく
        circle(mouseX, mouseY, 60);
    } else {
        // 離されている時は小さく
        circle(mouseX, mouseY, 30);
    }

    // 情報表示
    fill(0);
    textAlign(CENTER);
    text("マウスボタンをクリック（左・右・中）", width/2, 30);

    if (mouseIsPressed) {
        let buttonName = "";
        if (mouseButton === LEFT) buttonName = "左";
        else if (mouseButton === RIGHT) buttonName = "右";
        else if (mouseButton === CENTER) buttonName = "中";

        text(buttonName + "ボタンが押されています", width/2, height - 30);
    }
}
```

## マウスイベントの処理

### マウスイベント関数

- `mousePressed()`: マウスボタンが押された時
- `mouseReleased()`: マウスボタンが離された時
- `mouseClicked()`: クリックが完了した時
- `mouseMoved()`: マウスが動いた時（ボタンを押していない）
- `mouseDragged()`: マウスがドラッグされた時
- `mouseWheel()`: マウスホイールが回転した時

### サンプルコード3: お絵かきアプリ

```javascript
let currentColor;
let brushSize = 5;
let isEraser = false;

function setup() {
    createCanvas(600, 500);
    background(255);
    currentColor = color(0);

    // パレット領域を描画
    drawPalette();
}

function draw() {
    // マウスが描画領域内でドラッグされた場合
    if (mouseIsPressed && mouseY < 400) {
        if (isEraser) {
            // 消しゴムモード
            stroke(255);
            strokeWeight(brushSize * 3);
        } else {
            // 描画モード
            stroke(currentColor);
            strokeWeight(brushSize);
        }
        line(pmouseX, pmouseY, mouseX, mouseY);
    }

    // ブラシサイズインジケーター
    fill(255);
    noStroke();
    rect(0, 400, width, 100);

    // 現在の設定を表示
    fill(0);
    textAlign(LEFT);
    text("ブラシサイズ: " + brushSize, 10, 420);
    text("モード: " + (isEraser ? "消しゴム" : "ペン"), 10, 440);
    text("[+/-]でサイズ変更、[E]で消しゴム、[C]でクリア", 10, 460);

    // 現在の色を表示
    fill(currentColor);
    noStroke();
    rect(500, 410, 80, 80);
}

function drawPalette() {
    // カラーパレット
    let colors = [
        color(0),         // 黒
        color(255, 0, 0),   // 赤
        color(0, 255, 0),   // 緑
        color(0, 0, 255),   // 青
        color(255, 255, 0), // 黄
        color(255, 0, 255), // マゼンタ
        color(0, 255, 255), // シアン
        color(255)          // 白
    ];

    for (let i = 0; i < colors.length; i++) {
        fill(colors[i]);
        stroke(0);
        strokeWeight(1);
        rect(200 + i * 30, 410, 25, 25);
    }
}

function mousePressed() {
    // パレット領域をクリックした場合
    if (mouseY > 410 && mouseY < 435) {
        let index = floor((mouseX - 200) / 30);
        if (index >= 0 && index < 8) {
            let colors = [
                color(0),
                color(255, 0, 0),
                color(0, 255, 0),
                color(0, 0, 255),
                color(255, 255, 0),
                color(255, 0, 255),
                color(0, 255, 255),
                color(255)
            ];
            currentColor = colors[index];
            isEraser = false;
        }
    }
}

function keyPressed() {
    if (key === '+') {
        brushSize = min(brushSize + 2, 50);
    } else if (key === '-') {
        brushSize = max(brushSize - 2, 1);
    } else if (key === 'e' || key === 'E') {
        isEraser = !isEraser;
    } else if (key === 'c' || key === 'C') {
        background(255);
        drawPalette();
    }
}
```

### サンプルコード4: ドラッグ＆ドロップ

```javascript
let boxes = [];
let selectedBox = null;
let offsetX, offsetY;

function setup() {
    createCanvas(600, 400);

    // 初期ボックスを作成
    for (let i = 0; i < 5; i++) {
        boxes.push({
            x: random(50, width - 50),
            y: random(50, height - 50),
            w: 60,
            h: 60,
            color: color(random(255), random(255), random(255))
        });
    }
}

function draw() {
    background(240);

    // 説明テキスト
    fill(0);
    noStroke();
    text("ボックスをドラッグして移動", 10, 20);

    // ボックスを描画
    for (let box of boxes) {
        // 選択中のボックスは強調表示
        if (box === selectedBox) {
            stroke(255, 0, 0);
            strokeWeight(3);
        } else {
            stroke(0);
            strokeWeight(1);
        }

        fill(box.color);
        rect(box.x, box.y, box.w, box.h);
    }
}

function mousePressed() {
    // クリック位置にあるボックスを探す
    for (let i = boxes.length - 1; i >= 0; i--) {
        let box = boxes[i];
        if (mouseX > box.x && mouseX < box.x + box.w &&
            mouseY > box.y && mouseY < box.y + box.h) {
            selectedBox = box;
            offsetX = mouseX - box.x;
            offsetY = mouseY - box.y;

            // 選択したボックスを最前面に
            boxes.splice(i, 1);
            boxes.push(box);
            break;
        }
    }
}

function mouseDragged() {
    // 選択中のボックスを移動
    if (selectedBox) {
        selectedBox.x = mouseX - offsetX;
        selectedBox.y = mouseY - offsetY;
    }
}

function mouseReleased() {
    selectedBox = null;
}
```

### サンプルコード5: マウスホイール

```javascript
let zoomLevel = 1;
let shapes = [];

function setup() {
    createCanvas(600, 400);

    // ランダムな図形を生成
    for (let i = 0; i < 20; i++) {
        shapes.push({
            x: random(width),
            y: random(height),
            size: random(20, 50),
            color: color(random(255), random(255), random(255))
        });
    }
}

function draw() {
    background(240);

    // ズーム変換を適用
    push();
    translate(width/2, height/2);
    scale(zoomLevel);
    translate(-width/2, -height/2);

    // 図形を描画
    for (let shape of shapes) {
        fill(shape.color);
        noStroke();
        circle(shape.x, shape.y, shape.size);
    }

    pop();

    // 情報表示
    fill(0);
    noStroke();
    text("マウスホイールでズーム", 10, 20);
    text("ズームレベル: " + (zoomLevel * 100).toFixed(0) + "%", 10, 40);
}

function mouseWheel(event) {
    // マウスホイールの回転量に応じてズーム
    if (event.delta > 0) {
        zoomLevel *= 0.9;  // ズームアウト
    } else {
        zoomLevel *= 1.1;  // ズームイン
    }

    // ズームレベルを制限
    zoomLevel = constrain(zoomLevel, 0.5, 3);

    // デフォルトのスクロール動作を防ぐ
    return false;
}
```

## キーボード入力の処理

### キーボード関連の変数と関数

- `key`: 最後に押されたキー
- `keyCode`: キーのコード（特殊キー用）
- `keyIsPressed`: キーが押されているか
- `keyPressed()`: キーが押された時
- `keyReleased()`: キーが離された時
- `keyTyped()`: 文字キーが押された時

### サンプルコード6: キーボードで操作

```javascript
let player = {
    x: 300,
    y: 200,
    size: 30,
    speed: 5
};

let bullets = [];

function setup() {
    createCanvas(600, 400);
}

function draw() {
    background(50);

    // プレイヤーの移動
    if (keyIsPressed) {
        if (keyCode === LEFT_ARROW || key === 'a') {
            player.x -= player.speed;
        }
        if (keyCode === RIGHT_ARROW || key === 'd') {
            player.x += player.speed;
        }
        if (keyCode === UP_ARROW || key === 'w') {
            player.y -= player.speed;
        }
        if (keyCode === DOWN_ARROW || key === 's') {
            player.y += player.speed;
        }
    }

    // プレイヤーを画面内に制限
    player.x = constrain(player.x, player.size/2, width - player.size/2);
    player.y = constrain(player.y, player.size/2, height - player.size/2);

    // プレイヤーを描画
    fill(0, 255, 0);
    noStroke();
    circle(player.x, player.y, player.size);

    // 弾を更新・描画
    for (let i = bullets.length - 1; i >= 0; i--) {
        let bullet = bullets[i];
        bullet.x += bullet.vx;
        bullet.y += bullet.vy;

        fill(255, 255, 0);
        circle(bullet.x, bullet.y, 5);

        // 画面外の弾を削除
        if (bullet.x < 0 || bullet.x > width ||
            bullet.y < 0 || bullet.y > height) {
            bullets.splice(i, 1);
        }
    }

    // 操作説明
    fill(255);
    textAlign(LEFT);
    text("矢印キーまたはWASDで移動", 10, 20);
    text("スペースキーで弾を発射", 10, 40);
    text("弾の数: " + bullets.length, 10, 60);
}

function keyPressed() {
    // スペースキーで弾を発射
    if (key === ' ') {
        // マウス方向に向けて発射
        let angle = atan2(mouseY - player.y, mouseX - player.x);
        bullets.push({
            x: player.x,
            y: player.y,
            vx: cos(angle) * 10,
            vy: sin(angle) * 10
        });
    }
}
```

### サンプルコード7: テキスト入力

```javascript
let inputText = "";
let messages = [];
let cursorBlink = true;

function setup() {
    createCanvas(600, 400);
}

function draw() {
    background(240);

    // メッセージ履歴を表示
    fill(255);
    stroke(0);
    rect(50, 50, 500, 250);

    fill(0);
    noStroke();
    textAlign(LEFT);
    let y = 70;
    for (let msg of messages) {
        text(msg, 60, y);
        y += 20;
    }

    // 入力エリア
    fill(255);
    stroke(0);
    rect(50, 320, 500, 40);

    // 入力中のテキストを表示
    fill(0);
    text(inputText, 60, 345);

    // カーソルを点滅表示
    if (frameCount % 30 < 15) {
        stroke(0);
        line(60 + textWidth(inputText), 330,
             60 + textWidth(inputText), 350);
    }

    // 説明
    fill(0);
    text("文字を入力してEnterキーで送信", 50, 380);
}

function keyPressed() {
    if (keyCode === ENTER) {
        // Enterキーでメッセージを送信
        if (inputText.length > 0) {
            messages.push(inputText);
            inputText = "";

            // メッセージが多すぎたら古いものを削除
            if (messages.length > 10) {
                messages.shift();
            }
        }
    } else if (keyCode === BACKSPACE) {
        // バックスペースで1文字削除
        if (inputText.length > 0) {
            inputText = inputText.substring(0, inputText.length - 1);
        }
    }
}

function keyTyped() {
    // 通常の文字入力
    if (key !== 'Enter') {
        inputText += key;
    }
}
```

## 複合的なインタラクション

### サンプルコード8: ゲーム風インタラクション

```javascript
let game = {
    player: {x: 300, y: 300, size: 20, health: 100},
    enemies: [],
    score: 0,
    gameOver: false
};

function setup() {
    createCanvas(600, 400);

    // 敵を初期配置
    for (let i = 0; i < 5; i++) {
        spawnEnemy();
    }
}

function draw() {
    background(50);

    if (!game.gameOver) {
        // プレイヤーをマウスで操作
        game.player.x = mouseX;
        game.player.y = mouseY;

        // プレイヤーを描画
        fill(0, 255, 0);
        noStroke();
        circle(game.player.x, game.player.y, game.player.size);

        // 体力バー
        fill(255, 0, 0);
        rect(10, 10, 200, 20);
        fill(0, 255, 0);
        rect(10, 10, game.player.health * 2, 20);

        // 敵を更新・描画
        for (let i = game.enemies.length - 1; i >= 0; i--) {
            let enemy = game.enemies[i];

            // プレイヤーに向かって移動
            let angle = atan2(game.player.y - enemy.y,
                            game.player.x - enemy.x);
            enemy.x += cos(angle) * enemy.speed;
            enemy.y += sin(angle) * enemy.speed;

            // 敵を描画
            fill(255, 0, 0);
            circle(enemy.x, enemy.y, enemy.size);

            // 衝突判定
            let d = dist(game.player.x, game.player.y, enemy.x, enemy.y);
            if (d < (game.player.size + enemy.size) / 2) {
                game.player.health -= 10;
                game.enemies.splice(i, 1);
                spawnEnemy();

                if (game.player.health <= 0) {
                    game.gameOver = true;
                }
            }
        }

        // スコア更新
        game.score++;

        // スコア表示
        fill(255);
        textAlign(RIGHT);
        text("スコア: " + game.score, width - 10, 30);

    } else {
        // ゲームオーバー画面
        fill(255);
        textAlign(CENTER);
        textSize(32);
        text("GAME OVER", width/2, height/2);
        textSize(16);
        text("スコア: " + game.score, width/2, height/2 + 40);
        text("クリックでリスタート", width/2, height/2 + 80);
    }
}

function spawnEnemy() {
    // 画面端からランダムに敵を出現
    let side = floor(random(4));
    let enemy = {
        x: 0,
        y: 0,
        size: 15,
        speed: random(0.5, 2)
    };

    switch(side) {
        case 0: // 上
            enemy.x = random(width);
            enemy.y = 0;
            break;
        case 1: // 右
            enemy.x = width;
            enemy.y = random(height);
            break;
        case 2: // 下
            enemy.x = random(width);
            enemy.y = height;
            break;
        case 3: // 左
            enemy.x = 0;
            enemy.y = random(height);
            break;
    }

    game.enemies.push(enemy);
}

function mousePressed() {
    if (game.gameOver) {
        // ゲームをリセット
        game.player.health = 100;
        game.score = 0;
        game.gameOver = false;
        game.enemies = [];
        for (let i = 0; i < 5; i++) {
            spawnEnemy();
        }
    }
}
```

### サンプルコード9: 描画モード切り替え

```javascript
let mode = 'line';  // 現在の描画モード
let shapes = [];    // 描画した図形を保存
let currentShape = null;
let startX, startY;

function setup() {
    createCanvas(600, 400);
    background(255);
}

function draw() {
    background(255);

    // 保存された図形を描画
    for (let shape of shapes) {
        drawShape(shape);
    }

    // 現在描画中の図形をプレビュー
    if (mouseIsPressed && currentShape) {
        currentShape.endX = mouseX;
        currentShape.endY = mouseY;
        drawShape(currentShape);
    }

    // ツールバー
    drawToolbar();

    // カーソル表示
    stroke(0);
    strokeWeight(1);
    if (!mouseIsPressed) {
        if (mode === 'line') {
            line(mouseX - 5, mouseY - 5, mouseX + 5, mouseY + 5);
            line(mouseX - 5, mouseY + 5, mouseX + 5, mouseY - 5);
        } else if (mode === 'rect') {
            noFill();
            rect(mouseX - 5, mouseY - 5, 10, 10);
        } else if (mode === 'circle') {
            noFill();
            circle(mouseX, mouseY, 10);
        }
    }
}

function drawShape(shape) {
    stroke(shape.color);
    strokeWeight(shape.weight);

    if (shape.type === 'line') {
        line(shape.startX, shape.startY, shape.endX, shape.endY);
    } else if (shape.type === 'rect') {
        noFill();
        let w = shape.endX - shape.startX;
        let h = shape.endY - shape.startY;
        rect(shape.startX, shape.startY, w, h);
    } else if (shape.type === 'circle') {
        noFill();
        let d = dist(shape.startX, shape.startY, shape.endX, shape.endY);
        circle(shape.startX, shape.startY, d * 2);
    }
}

function drawToolbar() {
    // ツールバー背景
    fill(200);
    noStroke();
    rect(0, 0, width, 40);

    // ツールボタン
    let tools = ['line', 'rect', 'circle'];
    let labels = ['直線(L)', '四角(R)', '円(C)'];

    for (let i = 0; i < tools.length; i++) {
        if (mode === tools[i]) {
            fill(255, 200, 200);
        } else {
            fill(255);
        }
        stroke(0);
        rect(10 + i * 80, 5, 70, 30);

        fill(0);
        noStroke();
        textAlign(CENTER, CENTER);
        text(labels[i], 45 + i * 80, 20);
    }

    // クリアボタン
    fill(255);
    stroke(0);
    rect(width - 80, 5, 70, 30);
    fill(0);
    noStroke();
    text('クリア', width - 45, 20);
}

function mousePressed() {
    // ツールバーをクリック
    if (mouseY < 40) {
        if (mouseX < 250) {
            // ツール選択
            let toolIndex = floor(mouseX / 80);
            let tools = ['line', 'rect', 'circle'];
            if (toolIndex < tools.length) {
                mode = tools[toolIndex];
            }
        } else if (mouseX > width - 80) {
            // クリア
            shapes = [];
        }
    } else {
        // 図形の描画開始
        startX = mouseX;
        startY = mouseY;
        currentShape = {
            type: mode,
            startX: startX,
            startY: startY,
            endX: mouseX,
            endY: mouseY,
            color: color(random(255), random(255), random(255)),
            weight: 2
        };
    }
}

function mouseReleased() {
    if (currentShape && mouseY > 40) {
        currentShape.endX = mouseX;
        currentShape.endY = mouseY;
        shapes.push(currentShape);
    }
    currentShape = null;
}

function keyPressed() {
    // ショートカットキー
    if (key === 'l' || key === 'L') {
        mode = 'line';
    } else if (key === 'r' || key === 'R') {
        mode = 'rect';
    } else if (key === 'c' || key === 'C') {
        mode = 'circle';
    }
}
```

### サンプルコード10: ジェスチャー認識

```javascript
let gesture = [];
let isDrawing = false;
let recognizedShape = "";

function setup() {
    createCanvas(600, 400);
}

function draw() {
    background(240);

    // ジェスチャーを描画
    if (gesture.length > 1) {
        stroke(0, 0, 255);
        strokeWeight(3);
        noFill();
        beginShape();
        for (let point of gesture) {
            vertex(point.x, point.y);
        }
        endShape();
    }

    // 認識結果を表示
    fill(0);
    noStroke();
    textAlign(CENTER);
    textSize(24);
    if (recognizedShape !== "") {
        text("認識: " + recognizedShape, width/2, height/2);
    }

    textSize(16);
    text("マウスでジェスチャーを描いてください", width/2, 30);
    text("円、直線、ジグザグを認識します", width/2, 50);
}

function mousePressed() {
    gesture = [];
    isDrawing = true;
    recognizedShape = "";
}

function mouseDragged() {
    if (isDrawing) {
        gesture.push({x: mouseX, y: mouseY});
    }
}

function mouseReleased() {
    isDrawing = false;
    if (gesture.length > 10) {
        recognizedShape = recognizeGesture();
    }
}

function recognizeGesture() {
    // 簡単なジェスチャー認識
    let startPoint = gesture[0];
    let endPoint = gesture[gesture.length - 1];
    let distance = dist(startPoint.x, startPoint.y, endPoint.x, endPoint.y);

    // 始点と終点が近い場合は円
    if (distance < 50) {
        // 円かどうかをより詳しく確認
        let centerX = 0, centerY = 0;
        for (let point of gesture) {
            centerX += point.x;
            centerY += point.y;
        }
        centerX /= gesture.length;
        centerY /= gesture.length;

        let avgRadius = 0;
        for (let point of gesture) {
            avgRadius += dist(centerX, centerY, point.x, point.y);
        }
        avgRadius /= gesture.length;

        let variance = 0;
        for (let point of gesture) {
            let r = dist(centerX, centerY, point.x, point.y);
            variance += abs(r - avgRadius);
        }
        variance /= gesture.length;

        if (variance < 20) {
            return "円";
        }
    }

    // 直線性をチェック
    let totalAngleChange = 0;
    for (let i = 2; i < gesture.length; i++) {
        let angle1 = atan2(gesture[i-1].y - gesture[i-2].y,
                          gesture[i-1].x - gesture[i-2].x);
        let angle2 = atan2(gesture[i].y - gesture[i-1].y,
                          gesture[i].x - gesture[i-1].x);
        totalAngleChange += abs(angle2 - angle1);
    }

    if (totalAngleChange < 1) {
        return "直線";
    } else if (totalAngleChange > 10) {
        return "ジグザグ";
    }

    return "不明";
}
```

## 練習問題

### 問題1: マウスストーカー
マウスカーソルを追いかける複数の円を作成してください。それぞれ異なる速度で追従するようにしてください。

### 問題2: キーボードピアノ
キーボードのキーを押すと、対応する音（視覚的に表現）が出るピアノを作成してください。

### 問題3: ボタンUI
クリック可能な複数のボタンを作成し、それぞれ異なる動作をするようにしてください。

### 問題4: ドローイングツール
線の太さと色を選択できる簡単なお絵かきツールを作成してください。

### 問題5: 迷路ゲーム
キーボードで操作するキャラクターが迷路を進むゲームを作成してください。

## 解答

### 解答1: マウスストーカー

```javascript
let followers = [];

function setup() {
    createCanvas(600, 400);

    // 5つのフォロワーを作成
    for (let i = 0; i < 5; i++) {
        followers.push({
            x: width/2,
            y: height/2,
            size: 50 - i * 8,
            speed: 0.02 * (i + 1),
            color: color(100, 150 + i * 20, 255 - i * 40),
            trail: []
        });
    }
}

function draw() {
    background(240, 240, 255);

    // 各フォロワーを更新
    for (let i = 0; i < followers.length; i++) {
        let f = followers[i];

        // ターゲット位置を決定
        let targetX, targetY;
        if (i === 0) {
            // 最初のフォロワーはマウスを追う
            targetX = mouseX;
            targetY = mouseY;
        } else {
            // 他のフォロワーは前のフォロワーを追う
            targetX = followers[i-1].x;
            targetY = followers[i-1].y;
        }

        // イージングで移動
        f.x += (targetX - f.x) * f.speed;
        f.y += (targetY - f.y) * f.speed;

        // 軌跡を記録
        f.trail.push({x: f.x, y: f.y});
        if (f.trail.length > 20) {
            f.trail.shift();
        }

        // 軌跡を描画
        noFill();
        stroke(red(f.color), green(f.color), blue(f.color), 50);
        strokeWeight(2);
        beginShape();
        for (let point of f.trail) {
            vertex(point.x, point.y);
        }
        endShape();

        // フォロワーを描画
        fill(f.color);
        noStroke();
        circle(f.x, f.y, f.size);
    }

    // マウス位置を表示
    stroke(0);
    strokeWeight(2);
    line(mouseX - 10, mouseY, mouseX + 10, mouseY);
    line(mouseX, mouseY - 10, mouseX, mouseY + 10);
}
```

### 解答2: キーボードピアノ

```javascript
let keys = [];
let notes = ['C', 'D', 'E', 'F', 'G', 'A', 'B', 'C2'];
let keyMap = ['a', 's', 'd', 'f', 'g', 'h', 'j', 'k'];

function setup() {
    createCanvas(600, 400);

    // ピアノの鍵盤を作成
    for (let i = 0; i < 8; i++) {
        keys.push({
            x: 75 + i * 60,
            y: 150,
            w: 50,
            h: 150,
            note: notes[i],
            key: keyMap[i],
            isPressed: false,
            animation: 0
        });
    }
}

function draw() {
    background(100);

    // タイトル
    fill(255);
    textAlign(CENTER);
    textSize(24);
    text("キーボードピアノ", width/2, 50);

    // 鍵盤を描画
    for (let key of keys) {
        // アニメーション更新
        if (key.isPressed) {
            key.animation = min(key.animation + 0.3, 1);
        } else {
            key.animation = max(key.animation - 0.1, 0);
        }

        // 鍵盤の色
        if (key.isPressed) {
            fill(255, 200, 200);
        } else {
            fill(255);
        }

        // 影
        fill(0, 50);
        rect(key.x + 2, key.y + 2, key.w, key.h);

        // 鍵盤
        if (key.isPressed) {
            fill(255, 200, 200);
        } else {
            fill(255);
        }
        rect(key.x, key.y, key.w, key.h);

        // 音符表示
        fill(0);
        textAlign(CENTER, CENTER);
        textSize(20);
        text(key.note, key.x + key.w/2, key.y + key.h - 30);

        // キー表示
        textSize(16);
        text(key.key.toUpperCase(), key.x + key.w/2, key.y + key.h - 10);

        // 音の視覚化
        if (key.animation > 0) {
            noFill();
            stroke(255, 100, 100, 255 * (1 - key.animation));
            strokeWeight(3);
            circle(key.x + key.w/2, key.y - 50,
                  50 * key.animation);
        }
    }

    // 説明
    fill(255);
    noStroke();
    textAlign(CENTER);
    textSize(14);
    text("A S D F G H J K キーを押して演奏", width/2, height - 30);
}

function keyPressed() {
    for (let key of keys) {
        if (key.key === key.toLowerCase()) {
            key.isPressed = true;
        }
    }
}

function keyReleased() {
    for (let key of keys) {
        key.isPressed = false;
    }
}
```

### 解答3: ボタンUI

```javascript
let buttons = [];
let backgroundColor;

function setup() {
    createCanvas(600, 400);
    backgroundColor = color(240);

    // ボタンを作成
    buttons.push({
        x: 50, y: 50, w: 100, h: 40,
        label: "赤",
        action: () => { backgroundColor = color(255, 200, 200); }
    });

    buttons.push({
        x: 170, y: 50, w: 100, h: 40,
        label: "緑",
        action: () => { backgroundColor = color(200, 255, 200); }
    });

    buttons.push({
        x: 290, y: 50, w: 100, h: 40,
        label: "青",
        action: () => { backgroundColor = color(200, 200, 255); }
    });

    buttons.push({
        x: 410, y: 50, w: 100, h: 40,
        label: "リセット",
        action: () => { backgroundColor = color(240); }
    });

    buttons.push({
        x: 250, y: 150, w: 100, h: 40,
        label: "円を追加",
        action: () => { addRandomCircle(); }
    });
}

let circles = [];

function draw() {
    background(backgroundColor);

    // ボタンを描画
    for (let btn of buttons) {
        // マウスオーバーチェック
        let isHover = mouseX > btn.x && mouseX < btn.x + btn.w &&
                     mouseY > btn.y && mouseY < btn.y + btn.h;

        // ボタンの描画
        if (isHover) {
            fill(180);
        } else {
            fill(220);
        }
        stroke(0);
        strokeWeight(2);
        rect(btn.x, btn.y, btn.w, btn.h, 5);

        // ラベル
        fill(0);
        noStroke();
        textAlign(CENTER, CENTER);
        text(btn.label, btn.x + btn.w/2, btn.y + btn.h/2);
    }

    // 円を描画
    for (let c of circles) {
        fill(c.color);
        noStroke();
        circle(c.x, c.y, c.size);
    }
}

function mousePressed() {
    // ボタンクリックをチェック
    for (let btn of buttons) {
        if (mouseX > btn.x && mouseX < btn.x + btn.w &&
            mouseY > btn.y && mouseY < btn.y + btn.h) {
            btn.action();
        }
    }
}

function addRandomCircle() {
    circles.push({
        x: random(50, width - 50),
        y: random(200, height - 50),
        size: random(20, 60),
        color: color(random(255), random(255), random(255))
    });

    // 円が多すぎたら削除
    if (circles.length > 10) {
        circles.shift();
    }
}
```

### 解答4: ドローイングツール

```javascript
let brushSize = 5;
let brushColor;
let drawing = [];

function setup() {
    createCanvas(600, 500);
    background(255);
    brushColor = color(0);
}

function draw() {
    // キャンバス領域
    fill(255);
    stroke(0);
    strokeWeight(1);
    rect(0, 0, width, 400);

    // 描画済みの線を表示
    for (let stroke of drawing) {
        strokeWeight(stroke.size);
        stroke(stroke.color);
        line(stroke.x1, stroke.y1, stroke.x2, stroke.y2);
    }

    // ドラッグ中の描画
    if (mouseIsPressed && mouseY < 400 && pmouseY < 400) {
        drawing.push({
            x1: pmouseX,
            y1: pmouseY,
            x2: mouseX,
            y2: mouseY,
            size: brushSize,
            color: brushColor
        });
    }

    // コントロールパネル
    fill(200);
    noStroke();
    rect(0, 400, width, 100);

    // ブラシサイズコントロール
    fill(0);
    text("サイズ:", 20, 430);
    for (let i = 0; i < 5; i++) {
        let size = 5 + i * 5;
        if (brushSize === size) {
            fill(100);
        } else {
            fill(255);
        }
        stroke(0);
        strokeWeight(1);
        circle(80 + i * 40, 430, size);
    }

    // カラーパレット
    fill(0);
    noStroke();
    text("色:", 20, 470);
    let colors = [
        color(0), color(255, 0, 0), color(0, 255, 0),
        color(0, 0, 255), color(255, 255, 0), color(255)
    ];

    for (let i = 0; i < colors.length; i++) {
        fill(colors[i]);
        stroke(0);
        strokeWeight(1);
        rect(70 + i * 35, 455, 30, 30);
    }

    // クリアボタン
    fill(255);
    stroke(0);
    rect(width - 100, 420, 80, 40);
    fill(0);
    noStroke();
    textAlign(CENTER, CENTER);
    text("クリア", width - 60, 440);

    // 現在の設定表示
    fill(brushColor);
    noStroke();
    circle(400, 450, brushSize);
}

function mousePressed() {
    if (mouseY > 400) {
        // サイズ選択
        if (mouseY < 450) {
            for (let i = 0; i < 5; i++) {
                let x = 80 + i * 40;
                if (dist(mouseX, mouseY, x, 430) < 20) {
                    brushSize = 5 + i * 5;
                }
            }
        }

        // 色選択
        if (mouseY > 455 && mouseY < 485) {
            let colors = [
                color(0), color(255, 0, 0), color(0, 255, 0),
                color(0, 0, 255), color(255, 255, 0), color(255)
            ];

            for (let i = 0; i < colors.length; i++) {
                if (mouseX > 70 + i * 35 && mouseX < 100 + i * 35) {
                    brushColor = colors[i];
                }
            }
        }

        // クリアボタン
        if (mouseX > width - 100 && mouseY > 420 && mouseY < 460) {
            drawing = [];
            background(255);
        }
    }
}
```

### 解答5: 迷路ゲーム

```javascript
let maze = [
    [1,1,1,1,1,1,1,1,1,1,1,1],
    [1,0,0,0,1,0,0,0,0,0,0,1],
    [1,0,1,0,1,0,1,1,1,1,0,1],
    [1,0,1,0,0,0,0,0,0,1,0,1],
    [1,0,1,1,1,1,1,1,0,1,0,1],
    [1,0,0,0,0,0,0,0,0,0,0,1],
    [1,1,1,0,1,1,1,1,1,1,0,1],
    [1,0,0,0,0,0,0,0,0,0,0,1],
    [1,0,1,1,1,1,0,1,1,1,1,1],
    [1,0,0,0,0,0,0,0,0,0,2,1],
    [1,1,1,1,1,1,1,1,1,1,1,1]
];

let player = {x: 1, y: 1};
let cellSize = 40;
let gameWon = false;

function setup() {
    createCanvas(480, 440);
}

function draw() {
    background(240);

    // 迷路を描画
    for (let y = 0; y < maze.length; y++) {
        for (let x = 0; x < maze[y].length; x++) {
            if (maze[y][x] === 1) {
                // 壁
                fill(50);
            } else if (maze[y][x] === 2) {
                // ゴール
                fill(255, 255, 0);
            } else {
                // 通路
                fill(255);
            }
            noStroke();
            rect(x * cellSize, y * cellSize, cellSize, cellSize);
        }
    }

    // グリッドライン
    stroke(200);
    strokeWeight(1);
    for (let i = 0; i <= 12; i++) {
        line(i * cellSize, 0, i * cellSize, 11 * cellSize);
    }
    for (let i = 0; i <= 11; i++) {
        line(0, i * cellSize, 12 * cellSize, i * cellSize);
    }

    // プレイヤーを描画
    fill(0, 255, 0);
    noStroke();
    circle(player.x * cellSize + cellSize/2,
           player.y * cellSize + cellSize/2,
           cellSize * 0.8);

    // ゲームクリア表示
    if (gameWon) {
        fill(0, 200);
        rect(0, 0, width, height);
        fill(255);
        textAlign(CENTER, CENTER);
        textSize(32);
        text("ゴール！", width/2, height/2);
        textSize(16);
        text("スペースキーでリセット", width/2, height/2 + 40);
    }

    // 操作説明
    fill(0);
    textAlign(LEFT);
    textSize(12);
    text("矢印キーで移動", 10, height - 10);
}

function keyPressed() {
    if (gameWon && key === ' ') {
        // リセット
        player.x = 1;
        player.y = 1;
        gameWon = false;
        return;
    }

    let newX = player.x;
    let newY = player.y;

    if (keyCode === LEFT_ARROW) {
        newX--;
    } else if (keyCode === RIGHT_ARROW) {
        newX++;
    } else if (keyCode === UP_ARROW) {
        newY--;
    } else if (keyCode === DOWN_ARROW) {
        newY++;
    }

    // 移動可能かチェック
    if (maze[newY][newX] !== 1) {
        player.x = newX;
        player.y = newY;

        // ゴールチェック
        if (maze[newY][newX] === 2) {
            gameWon = true;
        }
    }
}
```

## まとめ

第5章では、インタラクションについて学びました：

- マウスの位置と状態の取得
- マウスイベント（クリック、ドラッグ、ホイール）の処理
- キーボード入力の処理
- 複合的なインタラクションの実装
- ゲームやツールの作成

これらの技術により、ユーザーと対話する動的でインタラクティブな作品を作ることができます。次の章では、プログラミングの基礎となる変数と条件分岐について学びます。