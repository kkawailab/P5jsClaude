# 第9章: 関数の作成と活用

## はじめに

この章では、関数の作成方法と活用法について学びます。関数を使うことで、コードの再利用性を高め、プログラムをより整理された形で記述できるようになります。

## 関数の定義と呼び出し

### 関数の基本

```javascript
// 基本的な関数の定義
function sayHello() {
    console.log("こんにちは！");
}

// 戻り値のある関数
function add(a, b) {
    return a + b;
}

// アロー関数
const multiply = (a, b) => a * b;

// 関数式
const divide = function(a, b) {
    if (b !== 0) {
        return a / b;
    }
    return 0;
};
```

### サンプルコード1: 関数の基本的な使い方

```javascript
// グローバル変数
let shapes = [];

function setup() {
    createCanvas(600, 400);

    // 10個の図形を作成
    for (let i = 0; i < 10; i++) {
        addRandomShape();
    }
}

function draw() {
    background(240);

    // すべての図形を描画
    for (let shape of shapes) {
        drawShape(shape);
    }

    // 情報表示
    displayInfo();
}

// 図形を追加する関数
function addRandomShape() {
    let newShape = {
        x: random(width),
        y: random(height),
        size: random(20, 60),
        type: random(['circle', 'square', 'triangle']),
        color: getRandomColor(),
        rotation: 0
    };
    shapes.push(newShape);
}

// ランダムな色を生成する関数
function getRandomColor() {
    return color(
        random(100, 255),
        random(100, 255),
        random(100, 255),
        200
    );
}

// 図形を描画する関数
function drawShape(shape) {
    push();
    translate(shape.x, shape.y);
    rotate(shape.rotation);

    fill(shape.color);
    noStroke();

    switch(shape.type) {
        case 'circle':
            circle(0, 0, shape.size);
            break;
        case 'square':
            rectMode(CENTER);
            square(0, 0, shape.size);
            break;
        case 'triangle':
            drawTriangle(shape.size);
            break;
    }

    pop();

    // 回転を更新
    shape.rotation += 0.01;
}

// 三角形を描画する補助関数
function drawTriangle(size) {
    let h = size * sqrt(3) / 2;
    triangle(
        0, -h/2,
        -size/2, h/2,
        size/2, h/2
    );
}

// 情報を表示する関数
function displayInfo() {
    fill(0);
    noStroke();
    text("図形の数: " + shapes.length, 10, 20);
    text("クリックで図形を追加", 10, 40);
    text("スペースキーでクリア", 10, 60);
}

// マウスクリック時の処理
function mousePressed() {
    addRandomShape();
}

// キー押下時の処理
function keyPressed() {
    if (key === ' ') {
        shapes = [];
    }
}
```

## パラメータと戻り値

### サンプルコード2: パラメータと戻り値の活用

```javascript
let points = [];
let currentTool = 'point';

function setup() {
    createCanvas(600, 400);
}

function draw() {
    background(240);

    // グリッドを描画
    drawGrid(20, color(200));

    // 点を描画
    for (let p of points) {
        fill(p.color);
        noStroke();
        circle(p.x, p.y, 10);
    }

    // 点が3つ以上ある場合、様々な計算を行う
    if (points.length >= 2) {
        // 2点間の距離
        let d = calculateDistance(points[0], points[1]);

        // 線を描画
        stroke(0, 100);
        line(points[0].x, points[0].y, points[1].x, points[1].y);

        // 距離を表示
        fill(0);
        noStroke();
        text("距離: " + d.toFixed(2), 10, height - 60);
    }

    if (points.length >= 3) {
        // 三角形の面積を計算
        let area = calculateTriangleArea(points[0], points[1], points[2]);

        // 三角形を描画
        fill(100, 150, 255, 100);
        stroke(0, 150, 255);
        triangle(
            points[0].x, points[0].y,
            points[1].x, points[1].y,
            points[2].x, points[2].y
        );

        // 面積を表示
        fill(0);
        noStroke();
        text("面積: " + area.toFixed(2), 10, height - 40);

        // 重心を計算して表示
        let centroid = calculateCentroid(points.slice(0, 3));
        fill(255, 0, 0);
        circle(centroid.x, centroid.y, 15);
    }

    // 情報表示
    displayToolInfo();
}

// グリッドを描画する関数
function drawGrid(spacing, gridColor) {
    stroke(gridColor);
    strokeWeight(0.5);

    for (let x = 0; x < width; x += spacing) {
        line(x, 0, x, height);
    }

    for (let y = 0; y < height; y += spacing) {
        line(0, y, width, y);
    }
}

// 2点間の距離を計算する関数
function calculateDistance(p1, p2) {
    let dx = p2.x - p1.x;
    let dy = p2.y - p1.y;
    return sqrt(dx * dx + dy * dy);
}

// 三角形の面積を計算する関数（ヘロンの公式）
function calculateTriangleArea(p1, p2, p3) {
    let a = calculateDistance(p1, p2);
    let b = calculateDistance(p2, p3);
    let c = calculateDistance(p3, p1);
    let s = (a + b + c) / 2;  // 半周長
    return sqrt(s * (s - a) * (s - b) * (s - c));
}

// 重心を計算する関数
function calculateCentroid(pointArray) {
    let sumX = 0;
    let sumY = 0;

    for (let p of pointArray) {
        sumX += p.x;
        sumY += p.y;
    }

    return {
        x: sumX / pointArray.length,
        y: sumY / pointArray.length
    };
}

// ツール情報を表示する関数
function displayToolInfo() {
    fill(0);
    noStroke();
    text("点の数: " + points.length, 10, 20);
    text("クリックで点を追加（最大3つ）", 10, 40);
    text("Rキーでリセット", 10, 60);
}

// マウスクリック処理
function mousePressed() {
    if (points.length < 3) {
        points.push({
            x: mouseX,
            y: mouseY,
            color: getColorByIndex(points.length)
        });
    }
}

// インデックスに応じた色を返す関数
function getColorByIndex(index) {
    const colors = [
        color(255, 100, 100),
        color(100, 255, 100),
        color(100, 100, 255)
    ];
    return colors[index % colors.length];
}

// キー押下処理
function keyPressed() {
    if (key === 'r' || key === 'R') {
        points = [];
    }
}
```

## スコープの理解

### サンプルコード3: ローカル変数とグローバル変数

```javascript
// グローバル変数
let globalCounter = 0;
let circles = [];

function setup() {
    createCanvas(600, 400);

    // setup内のローカル変数
    let initialCount = 5;

    // 初期の円を作成
    for (let i = 0; i < initialCount; i++) {
        createCircle();
    }
}

function draw() {
    background(240);

    // draw内のローカル変数
    let time = millis() / 1000;

    // 円を更新・描画
    updateAndDrawCircles();

    // 情報表示
    displayStats(time);
}

// 円を作成する関数
function createCircle() {
    // この関数内のローカル変数
    let newCircle = {
        x: random(width),
        y: random(height),
        size: random(20, 50),
        speed: random(1, 3),
        direction: random(TWO_PI),
        color: color(random(255), random(255), random(255), 150),
        id: globalCounter++  // グローバル変数を使用
    };

    circles.push(newCircle);
}

// 円を更新・描画する関数
function updateAndDrawCircles() {
    for (let circle of circles) {
        // 移動
        moveCircle(circle);

        // 描画
        drawCircle(circle);

        // 壁での跳ね返り
        checkBounds(circle);
    }
}

// 円を移動する関数
function moveCircle(c) {
    // パラメータcはこの関数内でのみ有効
    c.x += cos(c.direction) * c.speed;
    c.y += sin(c.direction) * c.speed;
}

// 円を描画する関数
function drawCircle(c) {
    fill(c.color);
    noStroke();
    circle(c.x, c.y, c.size);

    // IDを表示
    fill(0);
    textAlign(CENTER, CENTER);
    text(c.id, c.x, c.y);
}

// 境界チェック関数
function checkBounds(c) {
    // ローカル変数
    let radius = c.size / 2;

    if (c.x - radius < 0 || c.x + radius > width) {
        c.direction = PI - c.direction;
    }

    if (c.y - radius < 0 || c.y + radius > height) {
        c.direction = -c.direction;
    }
}

// 統計情報を表示する関数
function displayStats(elapsedTime) {
    // この関数内で計算される値
    let averageSize = calculateAverageSize();

    fill(0);
    textAlign(LEFT);
    text("円の数: " + circles.length, 10, 20);
    text("経過時間: " + elapsedTime.toFixed(1) + "秒", 10, 40);
    text("平均サイズ: " + averageSize.toFixed(1), 10, 60);
    text("総生成数: " + globalCounter, 10, 80);

    text("クリックで円を追加", 10, height - 20);
}

// 平均サイズを計算する関数
function calculateAverageSize() {
    if (circles.length === 0) return 0;

    let sum = 0;
    for (let c of circles) {
        sum += c.size;
    }

    return sum / circles.length;
}

// マウスクリック処理
function mousePressed() {
    createCircle();

    // 多すぎる場合は古いものを削除
    if (circles.length > 20) {
        circles.shift();
    }
}
```

## 再利用可能なコード

### サンプルコード4: ユーティリティ関数の作成

```javascript
// 汎用的なユーティリティ関数群

// 数学関連の関数
function clamp(value, min, max) {
    return Math.max(min, Math.min(max, value));
}

function lerp2D(p1, p2, t) {
    return {
        x: lerp(p1.x, p2.x, t),
        y: lerp(p1.y, p2.y, t)
    };
}

function randomInCircle(centerX, centerY, radius) {
    let angle = random(TWO_PI);
    let r = sqrt(random()) * radius;
    return {
        x: centerX + cos(angle) * r,
        y: centerY + sin(angle) * r
    };
}

// 描画関連の関数
function drawArrow(x1, y1, x2, y2, arrowSize = 10) {
    push();
    stroke(0);
    strokeWeight(2);
    line(x1, y1, x2, y2);

    let angle = atan2(y2 - y1, x2 - x1);
    translate(x2, y2);
    rotate(angle);

    line(0, 0, -arrowSize, -arrowSize/2);
    line(0, 0, -arrowSize, arrowSize/2);
    pop();
}

function drawDashedLine(x1, y1, x2, y2, dashLength = 5) {
    let distance = dist(x1, y1, x2, y2);
    let dashCount = floor(distance / dashLength / 2);

    for (let i = 0; i < dashCount; i++) {
        let t1 = (i * 2) * dashLength / distance;
        let t2 = (i * 2 + 1) * dashLength / distance;

        let sx = lerp(x1, x2, t1);
        let sy = lerp(y1, y2, t1);
        let ex = lerp(x1, x2, t2);
        let ey = lerp(y1, y2, t2);

        line(sx, sy, ex, ey);
    }
}

// UI関連の関数
function drawButton(x, y, w, h, label, isHovered = false) {
    push();

    if (isHovered) {
        fill(100, 150, 255);
        cursor(HAND);
    } else {
        fill(200);
        cursor(ARROW);
    }

    stroke(0);
    rect(x, y, w, h, 5);

    fill(isHovered ? 255 : 0);
    noStroke();
    textAlign(CENTER, CENTER);
    text(label, x + w/2, y + h/2);

    pop();
}

function isMouseOver(x, y, w, h) {
    return mouseX >= x && mouseX <= x + w &&
           mouseY >= y && mouseY <= y + h;
}

// メインプログラム
let particles = [];
let mode = 'spawn';

function setup() {
    createCanvas(600, 400);
}

function draw() {
    background(240);

    // パーティクルを更新
    updateParticles();

    // UI描画
    drawUI();

    // モードに応じた処理
    if (mode === 'connect') {
        drawConnections();
    }
}

function updateParticles() {
    for (let i = particles.length - 1; i >= 0; i--) {
        let p = particles[i];

        // 重力を適用
        p.vy += 0.1;

        // 位置を更新
        p.x += p.vx;
        p.y += p.vy;

        // 減衰
        p.vx *= 0.99;
        p.vy *= 0.99;

        // 寿命を減らす
        p.life--;

        // 描画
        let alpha = map(p.life, 0, 100, 0, 255);
        fill(p.color.levels[0], p.color.levels[1], p.color.levels[2], alpha);
        noStroke();
        circle(p.x, p.y, p.size);

        // 寿命が尽きたら削除
        if (p.life <= 0 || p.y > height) {
            particles.splice(i, 1);
        }
    }
}

function drawConnections() {
    stroke(0, 50);
    strokeWeight(1);

    for (let i = 0; i < particles.length; i++) {
        for (let j = i + 1; j < particles.length; j++) {
            let d = dist(particles[i].x, particles[i].y,
                        particles[j].x, particles[j].y);

            if (d < 100) {
                let alpha = map(d, 0, 100, 100, 0);
                stroke(0, alpha);
                drawDashedLine(
                    particles[i].x, particles[i].y,
                    particles[j].x, particles[j].y
                );
            }
        }
    }
}

function drawUI() {
    // ボタンを描画
    let spawnHover = isMouseOver(10, 10, 100, 30);
    drawButton(10, 10, 100, 30, "Spawn", spawnHover);

    let connectHover = isMouseOver(120, 10, 100, 30);
    drawButton(120, 10, 100, 30, "Connect", connectHover);

    let clearHover = isMouseOver(230, 10, 100, 30);
    drawButton(230, 10, 100, 30, "Clear", clearHover);

    // 情報表示
    fill(0);
    noStroke();
    text("パーティクル数: " + particles.length, 10, 60);
    text("モード: " + mode, 10, 80);

    // 矢印を描画（デモ用）
    if (particles.length >= 2) {
        drawArrow(
            particles[0].x, particles[0].y,
            particles[1].x, particles[1].y
        );
    }
}

function mousePressed() {
    // ボタンのクリック処理
    if (isMouseOver(10, 10, 100, 30)) {
        mode = 'spawn';
        spawnParticles();
    } else if (isMouseOver(120, 10, 100, 30)) {
        mode = mode === 'connect' ? 'normal' : 'connect';
    } else if (isMouseOver(230, 10, 100, 30)) {
        particles = [];
    } else if (mode === 'spawn') {
        // クリック位置にパーティクルを生成
        spawnParticlesAt(mouseX, mouseY);
    }
}

function spawnParticles() {
    for (let i = 0; i < 10; i++) {
        let pos = randomInCircle(width/2, height/2, 100);
        particles.push({
            x: pos.x,
            y: pos.y,
            vx: random(-2, 2),
            vy: random(-3, 0),
            size: random(5, 15),
            color: color(random(255), random(255), random(255)),
            life: 100
        });
    }
}

function spawnParticlesAt(x, y) {
    for (let i = 0; i < 5; i++) {
        particles.push({
            x: x + random(-10, 10),
            y: y + random(-10, 10),
            vx: random(-3, 3),
            vy: random(-4, -1),
            size: random(8, 20),
            color: color(random(200, 255), random(100, 200), random(0, 100)),
            life: 100
        });
    }
}
```

## 高階関数とコールバック

### サンプルコード5: 高階関数の活用

```javascript
// データ配列
let data = [];
let displayMode = 'all';

function setup() {
    createCanvas(600, 400);

    // サンプルデータを生成
    for (let i = 0; i < 20; i++) {
        data.push({
            x: random(width),
            y: random(height),
            value: random(100),
            category: random(['A', 'B', 'C']),
            active: random() > 0.5
        });
    }
}

function draw() {
    background(240);

    // フィルタリング関数を選択
    let filterFunc;
    switch(displayMode) {
        case 'active':
            filterFunc = item => item.active;
            break;
        case 'high':
            filterFunc = item => item.value > 50;
            break;
        case 'categoryA':
            filterFunc = item => item.category === 'A';
            break;
        default:
            filterFunc = () => true;
    }

    // データをフィルタリング
    let filteredData = filterData(data, filterFunc);

    // データを表示
    displayData(filteredData, drawDataPoint);

    // 統計情報を計算
    let stats = calculateStats(filteredData, [
        {name: "平均値", func: calculateAverage},
        {name: "最大値", func: calculateMax},
        {name: "最小値", func: calculateMin}
    ]);

    // UI表示
    displayUI(stats);
}

// 汎用的なフィルタリング関数
function filterData(dataArray, filterFunction) {
    return dataArray.filter(filterFunction);
}

// データ表示関数
function displayData(dataArray, drawFunction) {
    dataArray.forEach(drawFunction);
}

// データポイントを描画する関数
function drawDataPoint(item) {
    // カテゴリに応じた色
    let c;
    switch(item.category) {
        case 'A': c = color(255, 100, 100); break;
        case 'B': c = color(100, 255, 100); break;
        case 'C': c = color(100, 100, 255); break;
    }

    fill(c);
    noStroke();

    let size = map(item.value, 0, 100, 10, 30);

    if (item.active) {
        circle(item.x, item.y, size);
    } else {
        stroke(c);
        strokeWeight(2);
        noFill();
        circle(item.x, item.y, size);
    }

    // 値を表示
    fill(0);
    noStroke();
    textAlign(CENTER);
    textSize(10);
    text(floor(item.value), item.x, item.y - size/2 - 5);
}

// 統計計算関数
function calculateStats(dataArray, calculators) {
    let results = {};

    calculators.forEach(calc => {
        results[calc.name] = calc.func(dataArray);
    });

    return results;
}

// 計算関数群
function calculateAverage(arr) {
    if (arr.length === 0) return 0;
    let sum = arr.reduce((acc, item) => acc + item.value, 0);
    return sum / arr.length;
}

function calculateMax(arr) {
    if (arr.length === 0) return 0;
    return Math.max(...arr.map(item => item.value));
}

function calculateMin(arr) {
    if (arr.length === 0) return 0;
    return Math.min(...arr.map(item => item.value));
}

// UI表示関数
function displayUI(stats) {
    // 背景パネル
    fill(255, 255, 255, 200);
    stroke(0);
    rect(10, 10, 200, 150);

    // モードボタン
    let modes = ['all', 'active', 'high', 'categoryA'];
    let labels = ['すべて', 'アクティブ', '高値(>50)', 'カテゴリA'];

    for (let i = 0; i < modes.length; i++) {
        let isSelected = displayMode === modes[i];

        if (isSelected) {
            fill(100, 150, 255);
        } else {
            fill(200);
        }

        rect(20, 20 + i * 25, 80, 20);

        fill(isSelected ? 255 : 0);
        noStroke();
        textAlign(LEFT, CENTER);
        text(labels[i], 25, 30 + i * 25);
    }

    // 統計情報
    fill(0);
    textAlign(LEFT);
    let y = 130;

    for (let key in stats) {
        text(key + ": " + stats[key].toFixed(1), 110, y);
        y += 20;
    }
}

// マウスクリック処理
function mousePressed() {
    // モードボタンのクリック判定
    if (mouseX > 20 && mouseX < 100) {
        let modes = ['all', 'active', 'high', 'categoryA'];

        for (let i = 0; i < modes.length; i++) {
            if (mouseY > 20 + i * 25 && mouseY < 40 + i * 25) {
                displayMode = modes[i];
                break;
            }
        }
    }
}
```

## 練習問題

### 問題1: 電卓関数
四則演算を行う電卓関数を作成し、GUIで操作できるようにしてください。

### 問題2: 図形描画関数
様々な図形（星、ハート、花など）を描く関数を作成してください。

### 問題3: アニメーション関数
イージング関数を作成し、滑らかなアニメーションを実装してください。

### 問題4: データ処理関数
配列のデータを集計・分析する関数セットを作成してください。

### 問題5: ゲームユーティリティ
ゲーム開発で使える汎用関数（衝突判定、スコア管理など）を作成してください。

## 解答

### 解答1: 電卓関数

```javascript
// 電卓の状態
let calculator = {
    display: "0",
    previousValue: 0,
    operation: null,
    waitingForOperand: false
};

function setup() {
    createCanvas(400, 500);
}

function draw() {
    background(60);

    // ディスプレイ
    drawDisplay();

    // ボタン
    drawButtons();
}

// 計算関数群
function add(a, b) { return a + b; }
function subtract(a, b) { return a - b; }
function multiply(a, b) { return a * b; }
function divide(a, b) { return b !== 0 ? a / b : 0; }

// 計算実行関数
function calculate() {
    let inputValue = parseFloat(calculator.display);

    if (calculator.previousValue === null) {
        calculator.previousValue = inputValue;
    } else if (calculator.operation) {
        let result = performOperation(
            calculator.previousValue,
            inputValue,
            calculator.operation
        );

        calculator.display = String(result);
        calculator.previousValue = result;
    }

    calculator.waitingForOperand = true;
}

// 演算実行関数
function performOperation(firstOperand, secondOperand, operation) {
    switch(operation) {
        case '+': return add(firstOperand, secondOperand);
        case '-': return subtract(firstOperand, secondOperand);
        case '*': return multiply(firstOperand, secondOperand);
        case '/': return divide(firstOperand, secondOperand);
        default: return secondOperand;
    }
}

// 数字入力処理
function inputDigit(digit) {
    if (calculator.waitingForOperand) {
        calculator.display = String(digit);
        calculator.waitingForOperand = false;
    } else {
        calculator.display = calculator.display === '0' ?
            String(digit) : calculator.display + digit;
    }
}

// 演算子処理
function handleOperator(nextOperator) {
    let inputValue = parseFloat(calculator.display);

    if (calculator.previousValue === null) {
        calculator.previousValue = inputValue;
    } else if (calculator.operation) {
        let result = performOperation(
            calculator.previousValue,
            inputValue,
            calculator.operation
        );

        calculator.display = String(result);
        calculator.previousValue = result;
    }

    calculator.waitingForOperand = true;
    calculator.operation = nextOperator;
}

// クリア関数
function clear() {
    calculator.display = '0';
    calculator.previousValue = null;
    calculator.operation = null;
    calculator.waitingForOperand = false;
}

// ディスプレイ描画
function drawDisplay() {
    fill(200);
    rect(50, 50, 300, 60);

    fill(0);
    textAlign(RIGHT, CENTER);
    textSize(32);
    text(calculator.display, 340, 80);
}

// ボタン描画
function drawButtons() {
    let buttons = [
        ['7', '8', '9', '/'],
        ['4', '5', '6', '*'],
        ['1', '2', '3', '-'],
        ['C', '0', '=', '+']
    ];

    textAlign(CENTER, CENTER);

    for (let row = 0; row < 4; row++) {
        for (let col = 0; col < 4; col++) {
            let x = 50 + col * 75;
            let y = 150 + row * 75;
            let label = buttons[row][col];

            // ボタンの色
            if (isNaN(label) && label !== '.') {
                fill(100, 150, 255);
            } else {
                fill(200);
            }

            rect(x, y, 70, 70, 5);

            fill(0);
            textSize(24);
            text(label, x + 35, y + 35);
        }
    }
}

// マウスクリック処理
function mousePressed() {
    if (mouseY < 150 || mouseY > 450) return;
    if (mouseX < 50 || mouseX > 350) return;

    let col = floor((mouseX - 50) / 75);
    let row = floor((mouseY - 150) / 75);

    let buttons = [
        ['7', '8', '9', '/'],
        ['4', '5', '6', '*'],
        ['1', '2', '3', '-'],
        ['C', '0', '=', '+']
    ];

    let button = buttons[row][col];

    if (button === 'C') {
        clear();
    } else if (button === '=') {
        calculate();
    } else if (['+', '-', '*', '/'].includes(button)) {
        handleOperator(button);
    } else {
        inputDigit(button);
    }
}
```

続きの解答は文字数制限のため省略しますが、残りの問題も同様の構造で実装できます。

## まとめ

第9章では、関数の作成と活用について学びました：

- 関数の定義方法と呼び出し
- パラメータと戻り値の使い方
- スコープ（ローカル変数とグローバル変数）
- 再利用可能な関数の設計
- 高階関数とコールバック関数
- 実用的なユーティリティ関数の作成

関数を使いこなすことで、コードの再利用性と保守性が大幅に向上します。次の章では、クラスとオブジェクト指向プログラミングについて学びます。