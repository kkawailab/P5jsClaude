# 第8章: 配列とオブジェクト

## はじめに

この章では、複数のデータをまとめて扱うための配列と、関連するデータをグループ化するオブジェクトについて学びます。これらのデータ構造を使いこなすことで、より複雑で効率的なプログラムを作成できます。

## 配列の作成と操作

### 配列の基本

配列は、複数の値を順番に格納できるデータ構造です。

### サンプルコード1: 配列の基本操作

```javascript
// 配列の宣言と初期化
let numbers = [10, 20, 30, 40, 50];
let colors = [];
let words = ["こんにちは", "p5.js", "配列", "楽しい"];

function setup() {
    createCanvas(600, 400);

    // 配列に要素を追加
    colors.push(color(255, 0, 0));      // 赤
    colors.push(color(0, 255, 0));      // 緑
    colors.push(color(0, 0, 255));      // 青
    colors.push(color(255, 255, 0));    // 黄
    colors.push(color(255, 0, 255));    // マゼンタ

    console.log("配列の長さ: " + numbers.length);
    console.log("最初の要素: " + numbers[0]);
    console.log("最後の要素: " + numbers[numbers.length - 1]);
}

function draw() {
    background(240);

    // 配列の要素を使って図形を描画
    for (let i = 0; i < numbers.length; i++) {
        let x = 100 + i * 100;
        let y = 100;
        let size = numbers[i];

        // 色配列から色を選択
        fill(colors[i % colors.length]);
        circle(x, y, size * 2);

        // 数値を表示
        fill(0);
        textAlign(CENTER);
        text(numbers[i], x, y + 60);
    }

    // 単語配列を表示
    fill(0);
    textSize(20);
    for (let i = 0; i < words.length; i++) {
        text(words[i], 100, 250 + i * 30);
    }

    // マウスクリックで配列を更新
    if (mouseIsPressed) {
        // ランダムに要素を変更
        let index = floor(random(numbers.length));
        numbers[index] = random(10, 60);
    }
}
```

## 配列のメソッド

### サンプルコード2: 配列メソッドの活用

```javascript
let particles = [];
let history = [];
let maxHistory = 50;

function setup() {
    createCanvas(600, 400);
}

function draw() {
    background(240);

    // push() - 配列の末尾に要素を追加
    if (mouseIsPressed) {
        particles.push({
            x: mouseX,
            y: mouseY,
            size: random(5, 20),
            color: color(random(255), random(255), random(255))
        });
    }

    // 履歴に現在のマウス位置を追加
    history.push({x: mouseX, y: mouseY});

    // shift() - 配列の先頭要素を削除
    if (history.length > maxHistory) {
        history.shift();
    }

    // 履歴を線で表示
    noFill();
    stroke(0, 100);
    strokeWeight(2);
    beginShape();
    for (let point of history) {
        vertex(point.x, point.y);
    }
    endShape();

    // パーティクルを描画
    for (let i = particles.length - 1; i >= 0; i--) {
        let p = particles[i];
        fill(p.color);
        noStroke();
        circle(p.x, p.y, p.size);

        // サイズを減らす
        p.size *= 0.95;

        // splice() - 小さくなったパーティクルを削除
        if (p.size < 1) {
            particles.splice(i, 1);
        }
    }

    // 配列情報を表示
    fill(0);
    noStroke();
    text("パーティクル数: " + particles.length, 10, 20);
    text("履歴ポイント: " + history.length, 10, 40);

    // 配列メソッドの例
    if (frameCount % 60 === 0 && particles.length > 0) {
        // pop() - 最後の要素を削除
        particles.pop();

        // reverse() - 配列を逆順にする（時々実行）
        if (random(1) < 0.3) {
            particles.reverse();
        }
    }
}

function keyPressed() {
    if (key === 'c') {
        // 配列をクリア
        particles = [];
        history = [];
    } else if (key === 's') {
        // sort() - サイズでソート
        particles.sort((a, b) => a.size - b.size);
    }
}
```

### サンプルコード3: 配列の検索とフィルタリング

```javascript
let data = [];
let filteredData = [];
let searchRadius = 100;

function setup() {
    createCanvas(600, 400);

    // ランダムなデータポイントを生成
    for (let i = 0; i < 50; i++) {
        data.push({
            x: random(width),
            y: random(height),
            value: random(100),
            active: random(1) > 0.5
        });
    }
}

function draw() {
    background(240);

    // マウス周辺の円を表示
    noFill();
    stroke(0, 50);
    strokeWeight(2);
    circle(mouseX, mouseY, searchRadius * 2);

    // filter() - 条件に合う要素だけを抽出
    filteredData = data.filter(point => {
        let d = dist(mouseX, mouseY, point.x, point.y);
        return d < searchRadius;
    });

    // すべてのデータポイントを表示
    for (let point of data) {
        // includes() - 配列に含まれるかチェック
        let isNear = filteredData.includes(point);

        if (isNear) {
            fill(255, 0, 0);
        } else if (point.active) {
            fill(100, 150, 255);
        } else {
            fill(200);
        }

        noStroke();
        let size = map(point.value, 0, 100, 5, 20);
        circle(point.x, point.y, size);
    }

    // find() - 条件に合う最初の要素を検索
    let closest = data.find(point => {
        let d = dist(mouseX, mouseY, point.x, point.y);
        return d < 20;
    });

    if (closest) {
        stroke(255, 200, 0);
        strokeWeight(3);
        noFill();
        circle(closest.x, closest.y, 30);
    }

    // map() - 配列の要素を変換
    let values = data.map(point => point.value);
    let sum = values.reduce((acc, val) => acc + val, 0);
    let average = sum / values.length;

    // 情報表示
    fill(0);
    noStroke();
    text("総データ数: " + data.length, 10, 20);
    text("範囲内のデータ: " + filteredData.length, 10, 40);
    text("平均値: " + average.toFixed(2), 10, 60);

    // findIndex() - 条件に合う要素のインデックスを検索
    let maxIndex = data.findIndex(point => point.value === Math.max(...values));
    if (maxIndex !== -1) {
        stroke(0, 255, 0);
        strokeWeight(3);
        noFill();
        square(data[maxIndex].x - 15, data[maxIndex].y - 15, 30);
    }
}

function mousePressed() {
    // クリック位置に新しいデータポイントを追加
    data.push({
        x: mouseX,
        y: mouseY,
        value: random(100),
        active: true
    });
}
```

## オブジェクトの基本

### サンプルコード4: オブジェクトの作成と使用

```javascript
// プレイヤーオブジェクト
let player = {
    x: 300,
    y: 200,
    size: 30,
    speed: 5,
    color: null,
    health: 100,
    score: 0,

    // メソッド（オブジェクト内の関数）
    move: function(dx, dy) {
        this.x += dx * this.speed;
        this.y += dy * this.speed;
        this.x = constrain(this.x, this.size/2, width - this.size/2);
        this.y = constrain(this.y, this.size/2, height - this.size/2);
    },

    display: function() {
        fill(this.color);
        noStroke();
        circle(this.x, this.y, this.size);

        // 体力バー
        fill(255, 0, 0);
        rect(this.x - 20, this.y - 30, 40, 5);
        fill(0, 255, 0);
        rect(this.x - 20, this.y - 30, this.health * 0.4, 5);
    },

    takeDamage: function(amount) {
        this.health = max(0, this.health - amount);
    }
};

// 敵オブジェクトの配列
let enemies = [];

function setup() {
    createCanvas(600, 400);
    player.color = color(0, 150, 255);

    // 敵を生成
    for (let i = 0; i < 5; i++) {
        enemies.push({
            x: random(width),
            y: random(height),
            size: 20,
            speed: random(1, 3),
            color: color(255, 0, 0),

            moveTowards: function(target) {
                let angle = atan2(target.y - this.y, target.x - this.x);
                this.x += cos(angle) * this.speed;
                this.y += sin(angle) * this.speed;
            },

            display: function() {
                fill(this.color);
                noStroke();
                square(this.x - this.size/2, this.y - this.size/2, this.size);
            }
        });
    }
}

function draw() {
    background(240);

    // プレイヤーの移動
    if (keyIsPressed) {
        if (keyCode === LEFT_ARROW) player.move(-1, 0);
        if (keyCode === RIGHT_ARROW) player.move(1, 0);
        if (keyCode === UP_ARROW) player.move(0, -1);
        if (keyCode === DOWN_ARROW) player.move(0, 1);
    }

    // プレイヤーを表示
    player.display();

    // 敵を更新・表示
    for (let enemy of enemies) {
        enemy.moveTowards(player);
        enemy.display();

        // 衝突判定
        let d = dist(player.x, player.y, enemy.x, enemy.y);
        if (d < (player.size + enemy.size) / 2) {
            player.takeDamage(1);
            player.score = max(0, player.score - 10);

            // 敵を跳ね返す
            let angle = atan2(enemy.y - player.y, enemy.x - player.x);
            enemy.x = player.x + cos(angle) * (player.size + enemy.size);
            enemy.y = player.y + sin(angle) * (player.size + enemy.size);
        }
    }

    // スコアを更新
    if (frameCount % 30 === 0) {
        player.score++;
    }

    // 情報表示
    fill(0);
    textAlign(LEFT);
    text("体力: " + player.health, 10, 20);
    text("スコア: " + player.score, 10, 40);
    text("矢印キーで移動", 10, 60);

    // ゲームオーバー
    if (player.health <= 0) {
        background(200, 100, 100, 200);
        fill(255);
        textAlign(CENTER);
        textSize(32);
        text("GAME OVER", width/2, height/2);
        noLoop();
    }
}
```

## 配列とオブジェクトの組み合わせ

### サンプルコード5: パーティクルシステム

```javascript
let particleSystem = {
    particles: [],
    origin: null,

    init: function(x, y) {
        this.origin = createVector(x, y);
    },

    addParticle: function() {
        this.particles.push({
            position: createVector(this.origin.x, this.origin.y),
            velocity: createVector(random(-2, 2), random(-4, -1)),
            acceleration: createVector(0, 0.1),
            lifespan: 255,
            size: random(5, 15),
            color: color(random(200, 255), random(50, 150), random(0, 100))
        });
    },

    update: function() {
        for (let i = this.particles.length - 1; i >= 0; i--) {
            let p = this.particles[i];

            // 物理演算
            p.velocity.add(p.acceleration);
            p.position.add(p.velocity);
            p.lifespan -= 2;

            // 寿命が尽きたら削除
            if (p.lifespan < 0) {
                this.particles.splice(i, 1);
            }
        }
    },

    display: function() {
        for (let p of this.particles) {
            let alpha = map(p.lifespan, 0, 255, 0, 255);
            fill(red(p.color), green(p.color), blue(p.color), alpha);
            noStroke();
            circle(p.position.x, p.position.y, p.size);
        }
    }
};

// 複数のパーティクルシステム
let systems = [];

function setup() {
    createCanvas(600, 400);
}

function draw() {
    background(0, 25);

    // すべてのシステムを更新
    for (let system of systems) {
        // 新しいパーティクルを追加
        for (let i = 0; i < 3; i++) {
            system.addParticle();
        }

        system.update();
        system.display();
    }

    // 古いシステムを削除
    systems = systems.filter(system => system.particles.length > 0);

    // 情報表示
    fill(255);
    text("クリックで花火を追加", 10, 20);
    text("システム数: " + systems.length, 10, 40);

    let totalParticles = systems.reduce((sum, sys) => sum + sys.particles.length, 0);
    text("総パーティクル数: " + totalParticles, 10, 60);
}

function mousePressed() {
    // 新しいパーティクルシステムを作成
    let newSystem = Object.create(particleSystem);
    newSystem.particles = [];
    newSystem.init(mouseX, mouseY);
    systems.push(newSystem);
}
```

### サンプルコード6: データの集計と分析

```javascript
let students = [
    {name: "田中", math: 85, english: 78, science: 92},
    {name: "佐藤", math: 92, english: 88, science: 85},
    {name: "鈴木", math: 78, english: 95, science: 80},
    {name: "高橋", math: 88, english: 82, science: 90},
    {name: "伊藤", math: 95, english: 90, science: 88}
];

let chartType = "bar";  // "bar", "line", "pie"

function setup() {
    createCanvas(600, 400);

    // 各生徒の合計点を計算
    students.forEach(student => {
        student.total = student.math + student.english + student.science;
        student.average = student.total / 3;
    });

    // 成績順にソート
    students.sort((a, b) => b.total - a.total);
}

function draw() {
    background(240);

    if (chartType === "bar") {
        drawBarChart();
    } else if (chartType === "line") {
        drawLineChart();
    } else if (chartType === "pie") {
        drawPieChart();
    }

    // 凡例
    drawLegend();

    // 操作説明
    fill(0);
    textAlign(LEFT);
    text("キー: [B]棒グラフ [L]折れ線 [P]円グラフ", 10, height - 10);
}

function drawBarChart() {
    // 棒グラフ
    let barWidth = 80;
    let maxScore = 100;

    for (let i = 0; i < students.length; i++) {
        let student = students[i];
        let x = 100 + i * 100;

        // 各科目の棒
        let mathHeight = map(student.math, 0, maxScore, 0, 200);
        let englishHeight = map(student.english, 0, maxScore, 0, 200);
        let scienceHeight = map(student.science, 0, maxScore, 0, 200);

        fill(255, 100, 100);
        rect(x - 30, 300 - mathHeight, 20, mathHeight);

        fill(100, 255, 100);
        rect(x - 5, 300 - englishHeight, 20, englishHeight);

        fill(100, 100, 255);
        rect(x + 20, 300 - scienceHeight, 20, scienceHeight);

        // 名前
        fill(0);
        textAlign(CENTER);
        text(student.name, x + 5, 320);

        // 平均点
        text(student.average.toFixed(1), x + 5, 340);
    }

    // タイトル
    fill(0);
    textSize(20);
    text("成績棒グラフ", 250, 30);
    textSize(12);
}

function drawLineChart() {
    // 折れ線グラフ
    stroke(255, 100, 100);
    strokeWeight(2);
    noFill();

    // 数学
    beginShape();
    for (let i = 0; i < students.length; i++) {
        let x = 100 + i * 100;
        let y = map(students[i].math, 0, 100, 300, 100);
        vertex(x, y);
        circle(x, y, 8);
    }
    endShape();

    // 英語
    stroke(100, 255, 100);
    beginShape();
    for (let i = 0; i < students.length; i++) {
        let x = 100 + i * 100;
        let y = map(students[i].english, 0, 100, 300, 100);
        vertex(x, y);
        circle(x, y, 8);
    }
    endShape();

    // 理科
    stroke(100, 100, 255);
    beginShape();
    for (let i = 0; i < students.length; i++) {
        let x = 100 + i * 100;
        let y = map(students[i].science, 0, 100, 300, 100);
        vertex(x, y);
        circle(x, y, 8);
    }
    endShape();

    // 名前
    fill(0);
    noStroke();
    for (let i = 0; i < students.length; i++) {
        textAlign(CENTER);
        text(students[i].name, 100 + i * 100, 320);
    }

    // タイトル
    textSize(20);
    text("成績折れ線グラフ", 250, 30);
    textSize(12);
}

function drawPieChart() {
    // 円グラフ（合計点の割合）
    let total = students.reduce((sum, s) => sum + s.total, 0);
    let angle = 0;

    for (let student of students) {
        let proportion = student.total / total;
        let arcAngle = proportion * TWO_PI;

        fill(random(100, 255), random(100, 255), random(100, 255));
        arc(300, 200, 200, 200, angle, angle + arcAngle, PIE);

        // ラベル
        let labelAngle = angle + arcAngle / 2;
        let labelX = 300 + cos(labelAngle) * 120;
        let labelY = 200 + sin(labelAngle) * 120;

        fill(0);
        textAlign(CENTER);
        text(student.name, labelX, labelY);
        text((proportion * 100).toFixed(1) + "%", labelX, labelY + 15);

        angle += arcAngle;
    }

    // タイトル
    textSize(20);
    text("合計点の割合", 300, 50);
    textSize(12);
}

function drawLegend() {
    // 凡例
    let legendX = width - 100;
    let legendY = 100;

    fill(255, 100, 100);
    rect(legendX, legendY, 15, 15);
    fill(0);
    text("数学", legendX + 20, legendY + 12);

    fill(100, 255, 100);
    rect(legendX, legendY + 25, 15, 15);
    fill(0);
    text("英語", legendX + 20, legendY + 37);

    fill(100, 100, 255);
    rect(legendX, legendY + 50, 15, 15);
    fill(0);
    text("理科", legendX + 20, legendY + 62);
}

function keyPressed() {
    if (key === 'b' || key === 'B') {
        chartType = "bar";
    } else if (key === 'l' || key === 'L') {
        chartType = "line";
    } else if (key === 'p' || key === 'P') {
        chartType = "pie";
    }
}
```

## 多次元配列

### サンプルコード7: 2次元配列でゲームボード

```javascript
// ゲームボード（2次元配列）
let board = [];
let rows = 10;
let cols = 10;
let cellSize = 40;
let currentPlayer = 1;  // 1 or 2

function setup() {
    createCanvas(450, 450);

    // 2次元配列を初期化
    for (let i = 0; i < rows; i++) {
        board[i] = [];
        for (let j = 0; j < cols; j++) {
            board[i][j] = 0;  // 0: 空, 1: プレイヤー1, 2: プレイヤー2
        }
    }

    // 初期配置
    board[4][4] = 1;
    board[5][5] = 1;
    board[4][5] = 2;
    board[5][4] = 2;
}

function draw() {
    background(34, 139, 34);  // 緑

    // グリッドを描画
    stroke(0);
    strokeWeight(1);
    for (let i = 0; i <= rows; i++) {
        line(25, 25 + i * cellSize, 25 + cols * cellSize, 25 + i * cellSize);
    }
    for (let j = 0; j <= cols; j++) {
        line(25 + j * cellSize, 25, 25 + j * cellSize, 25 + rows * cellSize);
    }

    // 駒を描画
    noStroke();
    for (let i = 0; i < rows; i++) {
        for (let j = 0; j < cols; j++) {
            if (board[i][j] !== 0) {
                let x = 25 + j * cellSize + cellSize / 2;
                let y = 25 + i * cellSize + cellSize / 2;

                if (board[i][j] === 1) {
                    fill(0);  // 黒
                } else {
                    fill(255);  // 白
                }
                circle(x, y, cellSize * 0.8);
            }
        }
    }

    // マウス位置のハイライト
    let gridX = floor((mouseX - 25) / cellSize);
    let gridY = floor((mouseY - 25) / cellSize);

    if (gridX >= 0 && gridX < cols && gridY >= 0 && gridY < rows) {
        if (board[gridY][gridX] === 0 && isValidMove(gridY, gridX)) {
            fill(255, 255, 0, 100);
            rect(25 + gridX * cellSize, 25 + gridY * cellSize, cellSize, cellSize);
        }
    }

    // 現在のプレイヤー表示
    fill(currentPlayer === 1 ? 0 : 255);
    circle(width - 50, 50, 30);
    fill(0);
    text("現在: ", width - 100, 55);

    // 駒の数を数える
    let count1 = 0, count2 = 0;
    for (let i = 0; i < rows; i++) {
        for (let j = 0; j < cols; j++) {
            if (board[i][j] === 1) count1++;
            else if (board[i][j] === 2) count2++;
        }
    }

    text("黒: " + count1, 10, height - 20);
    text("白: " + count2, 10, height - 5);
}

function mousePressed() {
    let gridX = floor((mouseX - 25) / cellSize);
    let gridY = floor((mouseY - 25) / cellSize);

    if (gridX >= 0 && gridX < cols && gridY >= 0 && gridY < rows) {
        if (board[gridY][gridX] === 0 && isValidMove(gridY, gridX)) {
            // 駒を置く
            board[gridY][gridX] = currentPlayer;

            // ひっくり返す
            flipPieces(gridY, gridX);

            // プレイヤーを切り替え
            currentPlayer = currentPlayer === 1 ? 2 : 1;
        }
    }
}

function isValidMove(row, col) {
    // 8方向をチェック
    let directions = [
        [-1, -1], [-1, 0], [-1, 1],
        [0, -1],           [0, 1],
        [1, -1],  [1, 0],  [1, 1]
    ];

    for (let dir of directions) {
        if (checkDirection(row, col, dir[0], dir[1])) {
            return true;
        }
    }
    return false;
}

function checkDirection(row, col, dRow, dCol) {
    let opponent = currentPlayer === 1 ? 2 : 1;
    let r = row + dRow;
    let c = col + dCol;
    let foundOpponent = false;

    while (r >= 0 && r < rows && c >= 0 && c < cols) {
        if (board[r][c] === 0) return false;
        if (board[r][c] === opponent) {
            foundOpponent = true;
        } else if (board[r][c] === currentPlayer && foundOpponent) {
            return true;
        } else {
            return false;
        }
        r += dRow;
        c += dCol;
    }
    return false;
}

function flipPieces(row, col) {
    let directions = [
        [-1, -1], [-1, 0], [-1, 1],
        [0, -1],           [0, 1],
        [1, -1],  [1, 0],  [1, 1]
    ];

    for (let dir of directions) {
        if (checkDirection(row, col, dir[0], dir[1])) {
            flipInDirection(row, col, dir[0], dir[1]);
        }
    }
}

function flipInDirection(row, col, dRow, dCol) {
    let r = row + dRow;
    let c = col + dCol;
    let opponent = currentPlayer === 1 ? 2 : 1;

    while (board[r][c] === opponent) {
        board[r][c] = currentPlayer;
        r += dRow;
        c += dCol;
    }
}
```

## 練習問題

### 問題1: ToDoリスト
配列を使って、追加・削除・完了チェックができるToDoリストを作成してください。

### 問題2: 在庫管理
商品オブジェクトの配列を使って、在庫管理システムを作成してください。

### 問題3: 成績表
生徒の成績データを管理し、平均点や順位を計算するプログラムを作成してください。

### 問題4: 迷路生成
2次元配列を使って、ランダムな迷路を生成してください。

### 問題5: スネークゲーム
配列を使って、古典的なスネークゲームを作成してください。

## 解答

### 解答1: ToDoリスト

```javascript
let todos = [];
let inputText = "";
let nextId = 1;

function setup() {
    createCanvas(500, 600);

    // サンプルタスクを追加
    todos.push({id: nextId++, text: "p5.jsを学ぶ", completed: false});
    todos.push({id: nextId++, text: "配列を理解する", completed: true});
    todos.push({id: nextId++, text: "オブジェクトを使う", completed: false});
}

function draw() {
    background(240);

    // タイトル
    fill(0);
    textSize(24);
    text("ToDoリスト", 20, 40);

    // 入力欄
    fill(255);
    stroke(0);
    rect(20, 60, 300, 30);

    fill(0);
    noStroke();
    textSize(16);
    text(inputText, 25, 80);

    // カーソル
    if (frameCount % 30 < 15) {
        stroke(0);
        line(25 + textWidth(inputText), 70, 25 + textWidth(inputText), 85);
    }

    // 追加ボタン
    fill(100, 200, 100);
    rect(330, 60, 60, 30);
    fill(255);
    textAlign(CENTER, CENTER);
    text("追加", 360, 75);

    // ToDoリスト表示
    textAlign(LEFT);
    let y = 120;
    for (let todo of todos) {
        // チェックボックス
        stroke(0);
        fill(todo.completed ? color(100, 200, 100) : color(255));
        rect(20, y, 20, 20);

        if (todo.completed) {
            // チェックマーク
            stroke(255);
            strokeWeight(2);
            line(23, y + 10, 28, y + 15);
            line(28, y + 15, 37, y + 5);
            strokeWeight(1);
        }

        // テキスト
        fill(0);
        noStroke();
        textSize(16);
        if (todo.completed) {
            // 取り消し線
            text(todo.text, 50, y + 15);
            stroke(0);
            line(50, y + 10, 50 + textWidth(todo.text), y + 10);
        } else {
            text(todo.text, 50, y + 15);
        }

        // 削除ボタン
        fill(255, 100, 100);
        noStroke();
        rect(400, y, 60, 20);
        fill(255);
        textAlign(CENTER, CENTER);
        textSize(12);
        text("削除", 430, y + 10);

        textAlign(LEFT);
        y += 30;
    }

    // 統計情報
    let completed = todos.filter(t => t.completed).length;
    let remaining = todos.length - completed;

    fill(0);
    textSize(14);
    text("完了: " + completed + " / 残り: " + remaining, 20, height - 20);
}

function mousePressed() {
    // 追加ボタン
    if (mouseX > 330 && mouseX < 390 && mouseY > 60 && mouseY < 90) {
        if (inputText.length > 0) {
            todos.push({
                id: nextId++,
                text: inputText,
                completed: false
            });
            inputText = "";
        }
    }

    // チェックボックスと削除ボタン
    let y = 120;
    for (let i = 0; i < todos.length; i++) {
        // チェックボックス
        if (mouseX > 20 && mouseX < 40 && mouseY > y && mouseY < y + 20) {
            todos[i].completed = !todos[i].completed;
        }

        // 削除ボタン
        if (mouseX > 400 && mouseX < 460 && mouseY > y && mouseY < y + 20) {
            todos.splice(i, 1);
            break;
        }

        y += 30;
    }
}

function keyTyped() {
    if (key !== 'Enter') {
        inputText += key;
    }
}

function keyPressed() {
    if (keyCode === BACKSPACE && inputText.length > 0) {
        inputText = inputText.substring(0, inputText.length - 1);
    } else if (keyCode === ENTER && inputText.length > 0) {
        todos.push({
            id: nextId++,
            text: inputText,
            completed: false
        });
        inputText = "";
    }
}
```

### 解答2: 在庫管理

```javascript
let inventory = [
    {name: "リンゴ", quantity: 50, price: 100, category: "果物"},
    {name: "バナナ", quantity: 30, price: 80, category: "果物"},
    {name: "牛乳", quantity: 20, price: 200, category: "乳製品"},
    {name: "パン", quantity: 15, price: 150, category: "ベーカリー"},
    {name: "チーズ", quantity: 10, price: 300, category: "乳製品"}
];

let selectedItem = null;
let sortBy = "name";  // "name", "quantity", "price"

function setup() {
    createCanvas(600, 500);
}

function draw() {
    background(240);

    // タイトル
    fill(0);
    textSize(24);
    text("在庫管理システム", 20, 40);

    // ソートボタン
    drawButton(400, 20, 60, 30, "名前", sortBy === "name");
    drawButton(470, 20, 60, 30, "数量", sortBy === "quantity");
    drawButton(540, 20, 60, 30, "価格", sortBy === "price");

    // テーブルヘッダー
    fill(100);
    rect(20, 80, 560, 30);
    fill(255);
    textSize(14);
    text("商品名", 30, 100);
    text("カテゴリ", 150, 100);
    text("数量", 250, 100);
    text("価格", 320, 100);
    text("在庫額", 380, 100);
    text("操作", 460, 100);

    // 在庫リスト
    let y = 120;
    for (let item of inventory) {
        // 選択されているアイテムをハイライト
        if (item === selectedItem) {
            fill(255, 255, 200);
            rect(20, y - 15, 560, 30);
        }

        fill(0);
        text(item.name, 30, y);
        text(item.category, 150, y);
        text(item.quantity, 250, y);
        text("¥" + item.price, 320, y);
        text("¥" + (item.quantity * item.price), 380, y);

        // 操作ボタン
        drawButton(460, y - 12, 25, 20, "+", false);
        drawButton(490, y - 12, 25, 20, "-", false);
        drawButton(520, y - 12, 40, 20, "削除", false);

        y += 30;
    }

    // 統計情報
    let totalValue = inventory.reduce((sum, item) =>
        sum + item.quantity * item.price, 0);
    let totalItems = inventory.reduce((sum, item) =>
        sum + item.quantity, 0);

    fill(0);
    textSize(16);
    text("総商品数: " + totalItems, 20, 400);
    text("総在庫額: ¥" + totalValue, 20, 425);

    // 低在庫警告
    let lowStock = inventory.filter(item => item.quantity < 20);
    if (lowStock.length > 0) {
        fill(255, 0, 0);
        text("低在庫警告: " + lowStock.map(i => i.name).join(", "), 20, 450);
    }
}

function drawButton(x, y, w, h, label, active) {
    fill(active ? color(100, 150, 255) : color(200));
    rect(x, y, w, h);
    fill(active ? 255 : 0);
    textAlign(CENTER, CENTER);
    textSize(12);
    text(label, x + w/2, y + h/2);
    textAlign(LEFT, BASELINE);
}

function mousePressed() {
    // ソートボタン
    if (mouseY > 20 && mouseY < 50) {
        if (mouseX > 400 && mouseX < 460) {
            sortBy = "name";
            inventory.sort((a, b) => a.name.localeCompare(b.name));
        } else if (mouseX > 470 && mouseX < 530) {
            sortBy = "quantity";
            inventory.sort((a, b) => a.quantity - b.quantity);
        } else if (mouseX > 540 && mouseX < 600) {
            sortBy = "price";
            inventory.sort((a, b) => a.price - b.price);
        }
    }

    // 操作ボタン
    let y = 120;
    for (let i = 0; i < inventory.length; i++) {
        if (mouseY > y - 12 && mouseY < y + 8) {
            if (mouseX > 460 && mouseX < 485) {
                // 増加
                inventory[i].quantity++;
            } else if (mouseX > 490 && mouseX < 515) {
                // 減少
                inventory[i].quantity = max(0, inventory[i].quantity - 1);
            } else if (mouseX > 520 && mouseX < 560) {
                // 削除
                inventory.splice(i, 1);
                break;
            }
        }

        // アイテム選択
        if (mouseX > 20 && mouseX < 450 &&
            mouseY > y - 15 && mouseY < y + 15) {
            selectedItem = inventory[i];
        }

        y += 30;
    }
}
```

続きは文字数制限のため、次のメッセージで残りの解答を送ります。

## まとめ

第8章では、配列とオブジェクトについて学びました：

- 配列の作成と基本操作
- 配列メソッド（push、pop、shift、splice、filter、map等）
- オブジェクトの作成とプロパティ、メソッド
- 配列とオブジェクトの組み合わせ
- 多次元配列の使い方
- データの集計と分析

これらのデータ構造を活用することで、複雑なデータを効率的に管理し、より高度なプログラムを作成できるようになります。次の章では、関数の作成と活用について学びます。