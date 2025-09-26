# 第4章: アニメーションと動き

## はじめに

この章では、p5.jsでアニメーションを作成する方法を学びます。フレームレートの概念、変数を使った動きの制御、三角関数を使った滑らかな動き、そしてランダムな動きなど、動的な作品を作るための技術を習得します。

## フレームレートの概念

アニメーションは、静止画を高速で切り替えることで動きを表現します。

### フレームレートとは

- **フレーム**: 1枚の静止画
- **フレームレート**: 1秒間に表示するフレーム数（fps: frames per second）
- p5.jsのデフォルト: 60fps

### サンプルコード1: フレームレートの確認

```javascript
function setup() {
    createCanvas(500, 300);
}

function draw() {
    background(220);

    // 現在のフレームレートを取得して表示
    let fps = frameRate();

    fill(0);
    textSize(20);
    text("フレームレート: " + fps.toFixed(2) + " fps", 50, 50);

    // フレームカウント（プログラム開始からのフレーム数）
    text("フレームカウント: " + frameCount, 50, 100);

    // 経過時間（ミリ秒）
    text("経過時間: " + (millis() / 1000).toFixed(2) + " 秒", 50, 150);

    // フレームレートによる円の動き
    let x = (frameCount * 2) % width;
    fill(255, 0, 0);
    circle(x, 220, 40);
}

// キーボードで フレームレート変更
function keyPressed() {
    if (key === '1') {
        frameRate(10);  // 10fps に設定
    } else if (key === '2') {
        frameRate(30);  // 30fps に設定
    } else if (key === '3') {
        frameRate(60);  // 60fps に設定
    }
}
```

## 変数を使った動きの制御

### サンプルコード2: 基本的な移動

```javascript
// 位置と速度の変数
let xPos = 0;
let yPos = 200;
let xSpeed = 3;
let ySpeed = 0;

function setup() {
    createCanvas(600, 400);
}

function draw() {
    background(240);

    // 円を描画
    fill(100, 150, 255);
    noStroke();
    circle(xPos, yPos, 50);

    // 位置を更新
    xPos = xPos + xSpeed;
    yPos = yPos + ySpeed;

    // 壁での跳ね返り（水平方向）
    if (xPos > width - 25 || xPos < 25) {
        xSpeed = xSpeed * -1;  // 速度を反転
    }

    // 情報表示
    fill(0);
    text("X位置: " + xPos.toFixed(0), 10, 20);
    text("X速度: " + xSpeed, 10, 40);
}
```

### サンプルコード3: 加速度と重力

```javascript
let ball = {
    x: 100,
    y: 100,
    vx: 5,        // x方向の速度
    vy: 0,        // y方向の速度
    gravity: 0.3, // 重力加速度
    bounce: 0.8   // 跳ね返り係数
};

function setup() {
    createCanvas(600, 400);
}

function draw() {
    background(240, 240, 255);

    // ボールを描画
    fill(255, 100, 100);
    noStroke();
    circle(ball.x, ball.y, 40);

    // 重力を速度に加算
    ball.vy += ball.gravity;

    // 位置を更新
    ball.x += ball.vx;
    ball.y += ball.vy;

    // 床での跳ね返り
    if (ball.y > height - 20) {
        ball.y = height - 20;
        ball.vy *= -ball.bounce;  // 跳ね返りで速度減衰
    }

    // 壁での跳ね返り
    if (ball.x > width - 20 || ball.x < 20) {
        ball.vx *= -1;
    }

    // 天井での跳ね返り
    if (ball.y < 20) {
        ball.y = 20;
        ball.vy *= -1;
    }

    // 地面の描画
    stroke(0);
    strokeWeight(2);
    line(0, height - 1, width, height - 1);

    // 情報表示
    fill(0);
    noStroke();
    text("クリックでボールをリセット", 10, 20);
    text("Y速度: " + ball.vy.toFixed(2), 10, 40);
}

// マウスクリックでリセット
function mousePressed() {
    ball.x = mouseX;
    ball.y = mouseY;
    ball.vx = random(-10, 10);
    ball.vy = random(-10, 0);
}
```

## sin()とcos()を使った円運動

三角関数を使うと、滑らかで自然な動きを作れます。

### サンプルコード4: 円運動

```javascript
let angle = 0;
let radius = 150;

function setup() {
    createCanvas(500, 500);
}

function draw() {
    background(50);

    // 中心点
    let centerX = width / 2;
    let centerY = height / 2;

    // 円軌道を描画
    stroke(100);
    strokeWeight(1);
    noFill();
    circle(centerX, centerY, radius * 2);

    // 円運動の座標計算
    let x = centerX + cos(angle) * radius;
    let y = centerY + sin(angle) * radius;

    // 動く円を描画
    fill(255, 100, 100);
    noStroke();
    circle(x, y, 40);

    // 中心から円への線
    stroke(255, 255, 0);
    strokeWeight(2);
    line(centerX, centerY, x, y);

    // 角度を更新
    angle += 0.05;

    // 情報表示
    fill(255);
    noStroke();
    text("角度: " + (degrees(angle) % 360).toFixed(0) + "°", 10, 20);
    text("X: " + x.toFixed(0) + ", Y: " + y.toFixed(0), 10, 40);
}
```

### サンプルコード5: 波の動き

```javascript
let waveHeight = 100;
let waveSpeed = 0.02;
let offset = 0;

function setup() {
    createCanvas(600, 400);
}

function draw() {
    background(200, 230, 255);

    // 波を描画
    stroke(0, 100, 200);
    strokeWeight(3);
    noFill();

    beginShape();
    for (let x = 0; x <= width; x += 5) {
        // sin関数で波の高さを計算
        let y = height/2 + sin((x * 0.01) + offset) * waveHeight;
        vertex(x, y);
    }
    endShape();

    // 複数の波を重ねる
    stroke(0, 150, 255, 150);
    strokeWeight(2);
    beginShape();
    for (let x = 0; x <= width; x += 5) {
        let y = height/2 + sin((x * 0.02) + offset * 1.5) * (waveHeight * 0.5);
        vertex(x, y);
    }
    endShape();

    // オフセットを更新（波を動かす）
    offset += waveSpeed;

    // 浮かぶボール
    let ballX = width/2;
    let ballY = height/2 + sin((ballX * 0.01) + offset) * waveHeight;
    fill(255, 200, 0);
    noStroke();
    circle(ballX, ballY - 20, 40);

    // タイトル
    fill(0);
    text("正弦波のアニメーション", 10, 20);
}
```

### サンプルコード6: リサージュ図形

```javascript
let angleX = 0;
let angleY = 0;
let trail = [];  // 軌跡を保存する配列

function setup() {
    createCanvas(500, 500);
    background(0);
}

function draw() {
    // 半透明の黒で軌跡を徐々に消す
    fill(0, 10);
    noStroke();
    rect(0, 0, width, height);

    // リサージュ図形の座標計算
    let x = width/2 + cos(angleX) * 150;
    let y = height/2 + sin(angleY) * 150;

    // 軌跡を配列に追加
    trail.push({x: x, y: y});

    // 軌跡が長すぎたら古いものを削除
    if (trail.length > 100) {
        trail.shift();
    }

    // 軌跡を描画
    noFill();
    stroke(100, 200, 255);
    strokeWeight(2);
    beginShape();
    for (let point of trail) {
        vertex(point.x, point.y);
    }
    endShape();

    // 現在位置の円
    fill(255, 100, 100);
    noStroke();
    circle(x, y, 20);

    // 角度を更新（異なる速度で）
    angleX += 0.03;
    angleY += 0.05;

    // 情報表示
    fill(255);
    text("リサージュ曲線", 10, 20);
}
```

## ランダムな動き

### サンプルコード7: ランダムウォーク

```javascript
let walker = {
    x: 250,
    y: 250,
    stepSize: 3
};

let path = [];  // 経路を記録

function setup() {
    createCanvas(500, 500);
    background(255);

    // 初期位置を経路に追加
    path.push({x: walker.x, y: walker.y});
}

function draw() {
    // 経路を描画
    stroke(0, 50);
    strokeWeight(1);
    noFill();
    beginShape();
    for (let point of path) {
        vertex(point.x, point.y);
    }
    endShape();

    // ランダムな方向に移動
    let direction = floor(random(4));

    switch(direction) {
        case 0:  // 上
            walker.y -= walker.stepSize;
            break;
        case 1:  // 右
            walker.x += walker.stepSize;
            break;
        case 2:  // 下
            walker.y += walker.stepSize;
            break;
        case 3:  // 左
            walker.x -= walker.stepSize;
            break;
    }

    // 画面内に制限
    walker.x = constrain(walker.x, 0, width);
    walker.y = constrain(walker.y, 0, height);

    // 新しい位置を経路に追加
    path.push({x: walker.x, y: walker.y});

    // 経路が長すぎたら古いものを削除
    if (path.length > 1000) {
        path.shift();
    }

    // 現在位置を表示
    fill(255, 0, 0);
    noStroke();
    circle(walker.x, walker.y, 10);

    // 情報表示
    fill(0);
    rect(0, 0, 150, 40);
    fill(255);
    text("ランダムウォーク", 10, 20);
}
```

### サンプルコード8: パーリンノイズ

```javascript
let xOffset = 0;
let yOffset = 1000;

function setup() {
    createCanvas(600, 400);
}

function draw() {
    background(240);

    // パーリンノイズを使った滑らかな動き
    let x = noise(xOffset) * width;
    let y = noise(yOffset) * height;

    // メインの円
    fill(100, 150, 255);
    noStroke();
    circle(x, y, 50);

    // ノイズ値を可視化
    stroke(0);
    strokeWeight(1);
    noFill();

    // X方向のノイズグラフ
    beginShape();
    for (let i = 0; i < width; i += 5) {
        let noiseVal = noise(xOffset - 2 + i * 0.01);
        vertex(i, height - 50 + noiseVal * 40);
    }
    endShape();

    // オフセットを更新
    xOffset += 0.01;
    yOffset += 0.01;

    // 比較用: ランダムな動き
    let randomX = random(width);
    let randomY = random(height);

    fill(255, 100, 100, 100);
    circle(randomX, randomY, 30);

    // 情報表示
    fill(0);
    text("青: パーリンノイズ（滑らか）", 10, 20);
    text("赤: ランダム（不規則）", 10, 40);
}
```

## イージング（緩急のある動き）

### サンプルコード9: イージング

```javascript
let currentX = 0;
let currentY = 0;
let targetX = 0;
let targetY = 0;
let easing = 0.05;  // イージングの強さ

function setup() {
    createCanvas(600, 400);
    targetX = width / 2;
    targetY = height / 2;
}

function draw() {
    background(240, 240, 255);

    // ターゲット位置（マウス）
    targetX = mouseX;
    targetY = mouseY;

    // イージングを適用
    let dx = targetX - currentX;
    let dy = targetY - currentY;
    currentX += dx * easing;
    currentY += dy * easing;

    // ターゲット位置を表示
    stroke(200);
    strokeWeight(1);
    line(targetX - 10, targetY, targetX + 10, targetY);
    line(targetX, targetY - 10, targetX, targetY + 10);

    // イージングで動く円
    fill(100, 200, 255);
    noStroke();
    circle(currentX, currentY, 60);

    // 内側の円（より強いイージング）
    let innerX = currentX + (targetX - currentX) * 0.1;
    let innerY = currentY + (targetY - currentY) * 0.1;
    fill(255, 150, 150);
    circle(innerX, innerY, 30);

    // 情報表示
    fill(0);
    text("マウスを動かしてください", 10, 20);
    text("イージング係数: " + easing, 10, 40);
}

// キーボードでイージングを調整
function keyPressed() {
    if (keyCode === UP_ARROW) {
        easing = min(easing + 0.01, 1);
    } else if (keyCode === DOWN_ARROW) {
        easing = max(easing - 0.01, 0.01);
    }
}
```

## 複合的なアニメーション

### サンプルコード10: 太陽系シミュレーション

```javascript
let sun = {
    x: 300,
    y: 300,
    size: 60
};

let earth = {
    angle: 0,
    distance: 150,
    size: 30,
    speed: 0.02
};

let moon = {
    angle: 0,
    distance: 40,
    size: 10,
    speed: 0.1
};

function setup() {
    createCanvas(600, 600);
}

function draw() {
    background(10, 10, 30);

    // 星を描画（背景）
    for (let i = 0; i < 50; i++) {
        let x = random(width);
        let y = random(height);
        stroke(255, 255, 255, random(100, 255));
        strokeWeight(random(1, 2));
        point(x, y);
    }

    // 太陽
    fill(255, 200, 0);
    noStroke();
    circle(sun.x, sun.y, sun.size);

    // 太陽の光
    for (let i = 0; i < 3; i++) {
        fill(255, 200, 0, 50 - i * 15);
        circle(sun.x, sun.y, sun.size + i * 20);
    }

    // 地球の軌道
    noFill();
    stroke(100);
    strokeWeight(1);
    circle(sun.x, sun.y, earth.distance * 2);

    // 地球の位置計算
    let earthX = sun.x + cos(earth.angle) * earth.distance;
    let earthY = sun.y + sin(earth.angle) * earth.distance;

    // 地球
    fill(100, 150, 255);
    noStroke();
    circle(earthX, earthY, earth.size);

    // 月の軌道
    noFill();
    stroke(150);
    strokeWeight(0.5);
    circle(earthX, earthY, moon.distance * 2);

    // 月の位置計算
    let moonX = earthX + cos(moon.angle) * moon.distance;
    let moonY = earthY + sin(moon.angle) * moon.distance;

    // 月
    fill(200);
    noStroke();
    circle(moonX, moonY, moon.size);

    // 角度を更新
    earth.angle += earth.speed;
    moon.angle += moon.speed;

    // 情報表示
    fill(255);
    text("簡易太陽系モデル", 10, 20);
}
```

## 練習問題

### 問題1: バウンドボール
重力の影響を受けながら跳ねるボールを作成してください。床に当たるたびに跳ね返りの高さが減少するようにしてください。

### 問題2: 振り子
sin関数を使って、振り子の動きをシミュレートしてください。

### 問題3: 花火
クリックした位置から花火が打ち上がり、頂点で爆発して散るアニメーションを作成してください。

### 問題4: 追跡
複数の円が、マウスカーソルを異なる速度で追いかけるアニメーションを作成してください。

### 問題5: 時計
現在時刻を表示するアナログ時計を作成してください。針が滑らかに動くようにしてください。

## 解答

### 解答1: バウンドボール

```javascript
let balls = [];

function setup() {
    createCanvas(600, 400);

    // 初期ボールを作成
    balls.push({
        x: width/2,
        y: 50,
        vx: random(-5, 5),
        vy: 0,
        gravity: 0.4,
        bounce: 0.85,
        size: 30,
        color: color(random(255), random(255), random(255))
    });
}

function draw() {
    background(240);

    // 地面を描画
    fill(100);
    rect(0, height - 20, width, 20);

    // ボールを更新・描画
    for (let ball of balls) {
        // 重力を適用
        ball.vy += ball.gravity;

        // 位置を更新
        ball.x += ball.vx;
        ball.y += ball.vy;

        // 床との衝突
        if (ball.y > height - 20 - ball.size/2) {
            ball.y = height - 20 - ball.size/2;
            ball.vy *= -ball.bounce;
            ball.vx *= 0.99;  // 摩擦
        }

        // 壁との衝突
        if (ball.x < ball.size/2 || ball.x > width - ball.size/2) {
            ball.vx *= -0.9;
            ball.x = constrain(ball.x, ball.size/2, width - ball.size/2);
        }

        // ボールを描画
        fill(ball.color);
        noStroke();
        circle(ball.x, ball.y, ball.size);
    }

    // 説明
    fill(0);
    text("クリックで新しいボールを追加", 10, 20);
}

function mousePressed() {
    balls.push({
        x: mouseX,
        y: mouseY,
        vx: random(-5, 5),
        vy: 0,
        gravity: 0.4,
        bounce: 0.85,
        size: random(20, 40),
        color: color(random(255), random(255), random(255))
    });

    // ボールが多すぎたら古いものを削除
    if (balls.length > 10) {
        balls.shift();
    }
}
```

### 解答2: 振り子

```javascript
let pendulum = {
    angle: PI/4,      // 初期角度
    angleVel: 0,      // 角速度
    angleAcc: 0,      // 角加速度
    length: 200,      // 振り子の長さ
    damping: 0.995,   // 減衰
    gravity: 0.4
};

function setup() {
    createCanvas(600, 400);
}

function draw() {
    background(240);

    // 振り子の支点
    let originX = width/2;
    let originY = 100;

    // 振り子の位置計算
    let x = originX + pendulum.length * sin(pendulum.angle);
    let y = originY + pendulum.length * cos(pendulum.angle);

    // 角加速度を計算（振り子の運動方程式）
    pendulum.angleAcc = (-pendulum.gravity / pendulum.length) * sin(pendulum.angle);

    // 角速度と角度を更新
    pendulum.angleVel += pendulum.angleAcc;
    pendulum.angleVel *= pendulum.damping;  // 減衰
    pendulum.angle += pendulum.angleVel;

    // 支点を描画
    fill(50);
    noStroke();
    circle(originX, originY, 10);

    // 紐を描画
    stroke(0);
    strokeWeight(2);
    line(originX, originY, x, y);

    // 振り子の重りを描画
    fill(100, 150, 255);
    noStroke();
    circle(x, y, 40);

    // 軌跡を描画
    stroke(255, 100, 100, 100);
    strokeWeight(1);
    noFill();
    arc(originX, originY, pendulum.length*2, pendulum.length*2,
        PI/2 - PI/4, PI/2 + PI/4);

    // 情報表示
    fill(0);
    text("ドラッグで振り子を動かす", 10, 20);
    text("角度: " + degrees(pendulum.angle).toFixed(1) + "°", 10, 40);
}

function mouseDragged() {
    // マウスドラッグで振り子を動かす
    let dx = mouseX - width/2;
    let dy = mouseY - 100;
    pendulum.angle = atan2(dx, dy);
    pendulum.angleVel = 0;
}
```

### 解答3: 花火

```javascript
let fireworks = [];
let particles = [];

function setup() {
    createCanvas(600, 600);
}

function draw() {
    // 夜空の背景（トレイル効果）
    fill(0, 0, 30, 25);
    noStroke();
    rect(0, 0, width, height);

    // 花火を更新
    for (let i = fireworks.length - 1; i >= 0; i--) {
        let fw = fireworks[i];

        // 重力を適用
        fw.vy += 0.2;

        // 位置を更新
        fw.x += fw.vx;
        fw.y += fw.vy;

        // 花火を描画
        fill(255, 200, 100);
        noStroke();
        circle(fw.x, fw.y, 5);

        // 軌跡
        stroke(255, 200, 100, 100);
        strokeWeight(2);
        line(fw.x, fw.y, fw.x - fw.vx*2, fw.y - fw.vy*2);

        // 頂点で爆発
        if (fw.vy > 0 && fw.y < fw.explodeY) {
            // パーティクルを生成
            for (let j = 0; j < 50; j++) {
                let angle = random(TWO_PI);
                let speed = random(1, 5);
                particles.push({
                    x: fw.x,
                    y: fw.y,
                    vx: cos(angle) * speed,
                    vy: sin(angle) * speed,
                    color: fw.color,
                    life: 255
                });
            }
            fireworks.splice(i, 1);
        }
    }

    // パーティクルを更新
    for (let i = particles.length - 1; i >= 0; i--) {
        let p = particles[i];

        // 重力を適用
        p.vy += 0.1;

        // 位置を更新
        p.x += p.vx;
        p.y += p.vy;

        // 減速
        p.vx *= 0.99;
        p.vy *= 0.99;

        // ライフを減らす
        p.life -= 3;

        // パーティクルを描画
        fill(red(p.color), green(p.color), blue(p.color), p.life);
        noStroke();
        circle(p.x, p.y, map(p.life, 0, 255, 1, 4));

        // ライフが0になったら削除
        if (p.life <= 0) {
            particles.splice(i, 1);
        }
    }

    // 説明
    fill(255);
    noStroke();
    text("クリックで花火を打ち上げ", 10, 20);
}

function mousePressed() {
    // 新しい花火を作成
    fireworks.push({
        x: mouseX,
        y: height,
        vx: random(-2, 2),
        vy: random(-12, -8),
        explodeY: mouseY,
        color: color(random(255), random(255), random(255))
    });
}
```

### 解答4: 追跡

```javascript
let followers = [];

function setup() {
    createCanvas(600, 400);

    // 追跡者を作成
    for (let i = 0; i < 5; i++) {
        followers.push({
            x: random(width),
            y: random(height),
            size: 60 - i * 10,
            speed: 0.02 + i * 0.015,
            color: color(100 + i*30, 150, 255 - i*30)
        });
    }
}

function draw() {
    background(240, 240, 255);

    // マウス位置を表示
    stroke(200);
    strokeWeight(1);
    line(mouseX - 10, mouseY, mouseX + 10, mouseY);
    line(mouseX, mouseY - 10, mouseX, mouseY + 10);

    // 追跡者を更新・描画
    for (let follower of followers) {
        // イージングで追跡
        let dx = mouseX - follower.x;
        let dy = mouseY - follower.y;
        follower.x += dx * follower.speed;
        follower.y += dy * follower.speed;

        // 描画
        fill(follower.color);
        noStroke();
        circle(follower.x, follower.y, follower.size);
    }

    // 説明
    fill(0);
    text("マウスを動かしてください", 10, 20);
}
```

### 解答5: 時計

```javascript
function setup() {
    createCanvas(400, 400);
}

function draw() {
    background(240);

    // 現在時刻を取得
    let hr = hour();
    let mn = minute();
    let sc = second();
    let ms = millis() % 1000;

    // 時計の中心
    let cx = width/2;
    let cy = height/2;

    // 時計の外枠
    stroke(0);
    strokeWeight(8);
    noFill();
    circle(cx, cy, 350);

    // 文字盤の数字
    fill(0);
    noStroke();
    textAlign(CENTER, CENTER);
    textSize(20);
    for (let i = 1; i <= 12; i++) {
        let angle = radians(i * 30 - 90);
        let x = cx + cos(angle) * 140;
        let y = cy + sin(angle) * 140;
        text(i, x, y);
    }

    // 目盛り
    stroke(0);
    for (let i = 0; i < 60; i++) {
        let angle = radians(i * 6 - 90);
        let x1, y1, x2, y2;

        if (i % 5 === 0) {
            // 時の目盛り（長い）
            strokeWeight(3);
            x1 = cx + cos(angle) * 160;
            y1 = cy + sin(angle) * 160;
            x2 = cx + cos(angle) * 170;
            y2 = cy + sin(angle) * 170;
        } else {
            // 分の目盛り（短い）
            strokeWeight(1);
            x1 = cx + cos(angle) * 165;
            y1 = cy + sin(angle) * 165;
            x2 = cx + cos(angle) * 170;
            y2 = cy + sin(angle) * 170;
        }
        line(x1, y1, x2, y2);
    }

    // 時針
    let hourAngle = radians((hr % 12) * 30 + mn * 0.5 - 90);
    stroke(0);
    strokeWeight(6);
    line(cx, cy,
         cx + cos(hourAngle) * 80,
         cy + sin(hourAngle) * 80);

    // 分針
    let minuteAngle = radians(mn * 6 + sc * 0.1 - 90);
    strokeWeight(4);
    line(cx, cy,
         cx + cos(minuteAngle) * 120,
         cy + sin(minuteAngle) * 120);

    // 秒針（滑らかに動く）
    let secondAngle = radians((sc + ms/1000) * 6 - 90);
    stroke(255, 0, 0);
    strokeWeight(2);
    line(cx, cy,
         cx + cos(secondAngle) * 130,
         cy + sin(secondAngle) * 130);

    // 中心の円
    fill(0);
    noStroke();
    circle(cx, cy, 12);

    // デジタル時刻表示
    fill(0);
    textAlign(CENTER);
    textSize(16);
    let timeString = nf(hr, 2) + ":" + nf(mn, 2) + ":" + nf(sc, 2);
    text(timeString, cx, cy + 190);
}
```

## まとめ

第4章では、アニメーションと動きについて学びました：

- フレームレートの概念と制御
- 変数を使った位置と速度の管理
- 重力と加速度のシミュレーション
- sin/cos関数による円運動と波の表現
- ランダムとパーリンノイズを使った自然な動き
- イージングによる滑らかな動き

これらの技術を組み合わせることで、生き生きとしたアニメーションを作成できます。次の章では、マウスとキーボードによるインタラクションを学びます。