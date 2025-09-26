# 第6章: 変数と条件分岐

## はじめに

この章では、プログラミングの基礎となる変数と条件分岐について学びます。変数を使ってデータを保存・管理し、条件分岐で プログラムの流れを制御する方法を習得します。

## 変数の宣言と使用

### 変数とは

変数は、データを保存するための「箱」のようなものです。

### サンプルコード1: 変数の基本

```javascript
// グローバル変数（プログラム全体で使える）
let score = 0;
let playerName = "プレイヤー1";
let isGameOver = false;
let speed = 3.5;

function setup() {
    createCanvas(600, 400);

    // ローカル変数（setup関数内でのみ使える）
    let welcomeMessage = "ゲーム開始！";
    console.log(welcomeMessage);
}

function draw() {
    background(240);

    // 変数の値を使って描画
    fill(0);
    textSize(20);
    text("スコア: " + score, 50, 50);
    text("プレイヤー: " + playerName, 50, 80);
    text("速度: " + speed, 50, 110);
    text("ゲームオーバー: " + isGameOver, 50, 140);

    // 変数の値を更新
    score = score + 1;

    // スコアが1000を超えたらリセット
    if (score > 1000) {
        score = 0;
    }

    // 速度を使って円を動かす
    let x = (frameCount * speed) % width;
    fill(255, 0, 0);
    circle(x, 250, 50);
}

// マウスクリックで速度変更
function mousePressed() {
    speed = random(1, 10);
    playerName = "クリックした人";
}
```

## データ型の理解

JavaScriptには様々なデータ型があります。

### サンプルコード2: データ型の種類

```javascript
// 様々なデータ型の変数
let numberVar = 42;              // 数値型
let textVar = "こんにちは";      // 文字列型
let boolVar = true;              // 真偽値型（true/false）
let arrayVar = [1, 2, 3, 4, 5]; // 配列型
let objectVar = {                // オブジェクト型
    x: 100,
    y: 200,
    name: "円"
};

function setup() {
    createCanvas(600, 500);
}

function draw() {
    background(255);

    fill(0);
    textSize(16);
    let yPos = 30;

    // 数値型の表示と演算
    text("数値型: " + numberVar, 50, yPos);
    text("計算結果: " + (numberVar * 2), 250, yPos);
    yPos += 30;

    // 文字列型の表示と連結
    text("文字列型: " + textVar, 50, yPos);
    text("連結: " + textVar + "世界！", 250, yPos);
    yPos += 30;

    // 真偽値型の表示と反転
    text("真偽値型: " + boolVar, 50, yPos);
    text("反転: " + !boolVar, 250, yPos);
    yPos += 30;

    // 配列型の表示と要素アクセス
    text("配列型: " + arrayVar, 50, yPos);
    text("3番目の要素: " + arrayVar[2], 250, yPos);
    yPos += 30;

    // オブジェクト型の表示とプロパティアクセス
    text("オブジェクト型: " + objectVar.name, 50, yPos);
    text("座標: (" + objectVar.x + ", " + objectVar.y + ")", 250, yPos);

    // オブジェクトの座標に円を描画
    fill(100, 150, 255);
    circle(objectVar.x, objectVar.y, 50);

    // マウス位置でオブジェクトの座標を更新
    if (mouseIsPressed) {
        objectVar.x = mouseX;
        objectVar.y = mouseY;
    }

    // 型の変換例
    let numString = "123";
    let stringToNumber = parseInt(numString);  // 文字列を数値に変換
    let numberToString = String(456);          // 数値を文字列に変換

    fill(0);
    text("型変換の例:", 50, 400);
    text("文字列'123'を数値に: " + stringToNumber, 50, 430);
    text("数値456を文字列に: " + numberToString, 50, 460);
}
```

## if文による条件分岐

### サンプルコード3: if文の基本

```javascript
let circleX = 300;
let circleY = 200;
let circleSize = 50;
let circleColor;

function setup() {
    createCanvas(600, 400);
    circleColor = color(100, 150, 255);
}

function draw() {
    background(240);

    // マウスとの距離を計算
    let distance = dist(mouseX, mouseY, circleX, circleY);

    // 条件分岐で色を変更
    if (distance < circleSize / 2) {
        // マウスが円の内側にある場合
        circleColor = color(255, 100, 100);
        circleSize = 60;
    } else if (distance < circleSize) {
        // マウスが円の近くにある場合
        circleColor = color(255, 200, 100);
        circleSize = 55;
    } else {
        // マウスが円から離れている場合
        circleColor = color(100, 150, 255);
        circleSize = 50;
    }

    // 円を描画
    fill(circleColor);
    noStroke();
    circle(circleX, circleY, circleSize);

    // 画面端での跳ね返り
    if (circleX > width - circleSize/2 || circleX < circleSize/2) {
        // X方向の速度を反転
        circleX = constrain(circleX, circleSize/2, width - circleSize/2);
    }

    // 複数条件の組み合わせ
    if (mouseIsPressed && distance < circleSize / 2) {
        // マウスが押されていて、かつ円の内側にある場合
        circleX = mouseX;
        circleY = mouseY;
    }

    // 情報表示
    fill(0);
    text("マウスとの距離: " + distance.toFixed(2), 10, 20);
    text("円のサイズ: " + circleSize, 10, 40);
}
```

### サンプルコード4: 複雑な条件分岐

```javascript
let gameState = "title";  // "title", "playing", "gameover"
let playerHealth = 100;
let enemyCount = 0;
let score = 0;

function setup() {
    createCanvas(600, 400);
}

function draw() {
    // ゲーム状態に応じて画面を切り替え
    if (gameState === "title") {
        drawTitleScreen();
    } else if (gameState === "playing") {
        drawGameScreen();
        updateGame();
    } else if (gameState === "gameover") {
        drawGameOverScreen();
    }
}

function drawTitleScreen() {
    background(100, 100, 200);
    fill(255);
    textAlign(CENTER);
    textSize(48);
    text("ゲームタイトル", width/2, height/2 - 50);
    textSize(20);
    text("スペースキーでスタート", width/2, height/2 + 50);
}

function drawGameScreen() {
    background(240);

    // 体力バー
    fill(100);
    rect(50, 20, 200, 30);

    // 体力に応じて色を変える
    if (playerHealth > 60) {
        fill(0, 255, 0);  // 緑
    } else if (playerHealth > 30) {
        fill(255, 255, 0);  // 黄
    } else {
        fill(255, 0, 0);  // 赤
    }
    rect(50, 20, playerHealth * 2, 30);

    // スコア表示
    fill(0);
    textAlign(LEFT);
    textSize(20);
    text("スコア: " + score, 50, 80);
    text("敵の数: " + enemyCount, 50, 110);

    // プレイヤー
    fill(0, 0, 255);
    circle(mouseX, mouseY, 40);
}

function drawGameOverScreen() {
    background(200, 100, 100);
    fill(255);
    textAlign(CENTER);
    textSize(48);
    text("GAME OVER", width/2, height/2 - 50);
    textSize(24);
    text("最終スコア: " + score, width/2, height/2 + 20);
    textSize(20);
    text("Rキーでリスタート", width/2, height/2 + 80);
}

function updateGame() {
    // ゲーム中の更新処理
    score++;

    // ランダムに敵を追加
    if (random(100) < 2) {
        enemyCount++;
    }

    // 体力減少
    if (frameCount % 60 === 0) {
        playerHealth = max(0, playerHealth - 5);
    }

    // ゲームオーバー判定
    if (playerHealth <= 0 || enemyCount > 10) {
        gameState = "gameover";
    }
}

function keyPressed() {
    if (key === ' ' && gameState === "title") {
        // ゲーム開始
        gameState = "playing";
        playerHealth = 100;
        enemyCount = 0;
        score = 0;
    } else if (key === 'r' && gameState === "gameover") {
        // タイトルに戻る
        gameState = "title";
    }
}
```

## switch文の活用

### サンプルコード5: switch文

```javascript
let currentTool = "brush";  // 現在選択中のツール
let shapes = [];

function setup() {
    createCanvas(600, 400);
    background(255);
}

function draw() {
    // ツールバー
    drawToolbar();

    // 現在のツールに応じてカーソルを変更
    stroke(0);
    strokeWeight(1);
    noFill();

    switch(currentTool) {
        case "brush":
            // ブラシカーソル
            circle(mouseX, mouseY, 10);
            break;
        case "eraser":
            // 消しゴムカーソル
            rect(mouseX - 10, mouseY - 10, 20, 20);
            break;
        case "line":
            // 線カーソル
            line(mouseX - 5, mouseY - 5, mouseX + 5, mouseY + 5);
            break;
        case "circle":
            // 円カーソル
            circle(mouseX, mouseY, 15);
            break;
        case "rect":
            // 四角カーソル
            rect(mouseX - 7, mouseY - 7, 14, 14);
            break;
    }

    // マウスドラッグで描画
    if (mouseIsPressed && mouseY > 50) {
        switch(currentTool) {
            case "brush":
                stroke(0);
                strokeWeight(3);
                line(pmouseX, pmouseY, mouseX, mouseY);
                break;
            case "eraser":
                stroke(255);
                strokeWeight(20);
                line(pmouseX, pmouseY, mouseX, mouseY);
                break;
            // 他のツールは mouseReleased で処理
        }
    }
}

function drawToolbar() {
    // ツールバー背景
    fill(200);
    noStroke();
    rect(0, 0, width, 50);

    // ツールボタン
    let tools = ["brush", "eraser", "line", "circle", "rect"];
    let labels = ["ブラシ", "消しゴム", "直線", "円", "四角"];

    for (let i = 0; i < tools.length; i++) {
        // 選択中のツールはハイライト
        if (currentTool === tools[i]) {
            fill(255, 200, 200);
        } else {
            fill(255);
        }

        stroke(0);
        strokeWeight(1);
        rect(10 + i * 80, 10, 70, 30);

        fill(0);
        noStroke();
        textAlign(CENTER, CENTER);
        text(labels[i], 45 + i * 80, 25);
    }
}

function mousePressed() {
    // ツールバーをクリック
    if (mouseY < 50) {
        let toolIndex = floor(mouseX / 80);
        let tools = ["brush", "eraser", "line", "circle", "rect"];
        if (toolIndex < tools.length) {
            currentTool = tools[toolIndex];
        }
    }
}

// キーボードショートカット
function keyPressed() {
    switch(key) {
        case 'b':
        case 'B':
            currentTool = "brush";
            break;
        case 'e':
        case 'E':
            currentTool = "eraser";
            break;
        case 'l':
        case 'L':
            currentTool = "line";
            break;
        case 'c':
        case 'C':
            currentTool = "circle";
            break;
        case 'r':
        case 'R':
            currentTool = "rect";
            break;
        case ' ':
            // スペースキーでクリア
            background(255);
            break;
    }
}
```

## 論理演算子

### サンプルコード6: AND、OR、NOT

```javascript
let checkBox1 = false;
let checkBox2 = false;
let checkBox3 = false;

function setup() {
    createCanvas(600, 400);
}

function draw() {
    background(240);

    // チェックボックスを描画
    drawCheckBox(50, 50, checkBox1, "条件A");
    drawCheckBox(50, 100, checkBox2, "条件B");
    drawCheckBox(50, 150, checkBox3, "条件C");

    // 論理演算の結果を表示
    fill(0);
    textSize(16);
    text("論理演算の結果:", 250, 30);

    // AND演算
    let andResult = checkBox1 && checkBox2;
    text("A AND B: " + andResult, 250, 60);
    if (andResult) {
        fill(0, 255, 0);
        circle(450, 55, 20);
    }

    // OR演算
    let orResult = checkBox1 || checkBox2;
    fill(0);
    text("A OR B: " + orResult, 250, 90);
    if (orResult) {
        fill(0, 255, 0);
        circle(450, 85, 20);
    }

    // NOT演算
    let notResult = !checkBox1;
    fill(0);
    text("NOT A: " + notResult, 250, 120);
    if (notResult) {
        fill(0, 255, 0);
        circle(450, 115, 20);
    }

    // 複雑な条件
    let complexResult = (checkBox1 && checkBox2) || (!checkBox3);
    fill(0);
    text("(A AND B) OR (NOT C): " + complexResult, 250, 150);
    if (complexResult) {
        fill(0, 255, 0);
        circle(450, 145, 20);
    }

    // 実用例：すべての条件が満たされた場合
    if (checkBox1 && checkBox2 && checkBox3) {
        fill(255, 200, 0);
        rect(200, 200, 200, 100);
        fill(0);
        textAlign(CENTER, CENTER);
        text("すべての条件が満たされました！", 300, 250);
        textAlign(LEFT, BASELINE);
    }

    // 実用例：いずれかの条件が満たされた場合
    if (checkBox1 || checkBox2 || checkBox3) {
        fill(100, 150, 255, 100);
        rect(200, 320, 200, 60);
        fill(0);
        text("少なくとも1つの条件が満たされています", 210, 355);
    }
}

function drawCheckBox(x, y, checked, label) {
    // チェックボックスの枠
    stroke(0);
    strokeWeight(2);
    fill(255);
    rect(x, y, 20, 20);

    // チェックマーク
    if (checked) {
        stroke(0, 200, 0);
        strokeWeight(3);
        line(x + 3, y + 10, x + 8, y + 15);
        line(x + 8, y + 15, x + 17, y + 5);
    }

    // ラベル
    fill(0);
    noStroke();
    text(label, x + 30, y + 15);
}

function mousePressed() {
    // チェックボックスをクリック
    if (mouseX > 50 && mouseX < 70) {
        if (mouseY > 50 && mouseY < 70) {
            checkBox1 = !checkBox1;
        } else if (mouseY > 100 && mouseY < 120) {
            checkBox2 = !checkBox2;
        } else if (mouseY > 150 && mouseY < 170) {
            checkBox3 = !checkBox3;
        }
    }
}
```

## 三項演算子

### サンプルコード7: 条件 ? 真の場合 : 偽の場合

```javascript
let score = 0;
let timeLeft = 60;
let gameActive = true;

function setup() {
    createCanvas(600, 400);
}

function draw() {
    // 背景色を時間に応じて変更（三項演算子使用）
    let bgColor = timeLeft > 10 ? color(240, 240, 255) : color(255, 200, 200);
    background(bgColor);

    // タイマー更新
    if (gameActive && frameCount % 60 === 0) {
        timeLeft = max(0, timeLeft - 1);
    }

    // ゲーム状態を三項演算子で決定
    gameActive = timeLeft > 0 ? true : false;

    // スコア表示（色を条件で変更）
    let scoreColor = score > 50 ? color(0, 200, 0) : color(0);
    fill(scoreColor);
    textSize(32);
    text("スコア: " + score, 50, 50);

    // タイマー表示（警告色を条件で変更）
    let timerColor = timeLeft <= 10 ? color(255, 0, 0) : color(0);
    fill(timerColor);
    text("時間: " + timeLeft, 50, 100);

    // ゲーム状態表示
    let statusText = gameActive ? "プレイ中" : "ゲーム終了";
    let statusColor = gameActive ? color(0, 150, 0) : color(150, 0, 0);
    fill(statusColor);
    text(statusText, 50, 150);

    // クリック可能エリア（三項演算子でサイズ変更）
    let circleSize = gameActive ? 100 : 50;
    let circleColor = gameActive ? color(100, 150, 255) : color(150);

    fill(circleColor);
    noStroke();
    circle(width/2, height/2, circleSize);

    // ヒントテキスト（条件でメッセージ変更）
    fill(0);
    textSize(16);
    textAlign(CENTER);
    let hintText = gameActive ?
        "円をクリックして得点！" :
        "Rキーでリスタート";
    text(hintText, width/2, height - 50);
    textAlign(LEFT);
}

function mousePressed() {
    // ゲーム中のみクリック判定
    if (gameActive) {
        let distance = dist(mouseX, mouseY, width/2, height/2);
        let targetSize = gameActive ? 100 : 50;

        // 円内をクリックしたら得点（三項演算子で得点計算）
        score += distance < targetSize/2 ? 10 : 0;
    }
}

function keyPressed() {
    if (key === 'r' || key === 'R') {
        // リスタート
        score = 0;
        timeLeft = 60;
        gameActive = true;
    }
}
```

## スコープと変数の寿命

### サンプルコード8: グローバル変数とローカル変数

```javascript
// グローバル変数（プログラム全体で使用可能）
let globalCounter = 0;
let globalMessage = "グローバルメッセージ";

function setup() {
    createCanvas(600, 400);

    // ローカル変数（setup関数内のみ有効）
    let localSetupVar = "setupの中だけ";
    console.log("Setup: " + localSetupVar);

    // グローバル変数にアクセス
    globalMessage = "Setupで変更されました";
}

function draw() {
    background(240);

    // ローカル変数（draw関数内のみ有効）
    let localDrawVar = frameCount % 100;

    // グローバル変数を更新
    globalCounter++;

    // ブロックスコープ
    if (mouseIsPressed) {
        // このブロック内のみ有効
        let blockVar = "ブロック内変数";
        fill(255, 0, 0);
        text(blockVar, mouseX, mouseY);
    }

    // 情報表示
    fill(0);
    textSize(16);
    text("グローバルカウンター: " + globalCounter, 50, 50);
    text("グローバルメッセージ: " + globalMessage, 50, 80);
    text("ローカル変数（draw）: " + localDrawVar, 50, 110);

    // forループのスコープ
    for (let i = 0; i < 5; i++) {
        // i はこのループ内のみ有効
        let x = 100 + i * 80;
        let y = 200;

        fill(100, 150, 255);
        circle(x, y, 50);

        fill(255);
        textAlign(CENTER, CENTER);
        text(i, x, y);
    }

    textAlign(LEFT, BASELINE);

    // 関数を呼び出し
    displayLocalExample();
}

function displayLocalExample() {
    // この関数内のローカル変数
    let functionLocal = "関数内ローカル変数";

    // グローバル変数にアクセス可能
    fill(0, 100, 0);
    text("関数内から: " + globalMessage, 50, 300);
    text(functionLocal, 50, 330);
}

function mousePressed() {
    // グローバル変数を変更
    globalMessage = "マウスでクリックされました";
    globalCounter = 0;
}
```

## 練習問題

### 問題1: 信号機シミュレーション
変数と条件分岐を使って、自動的に色が変わる信号機を作成してください。

### 問題2: じゃんけんゲーム
プレイヤーとコンピュータのじゃんけんゲームを作成してください。

### 問題3: 温度計
マウスのY座標に応じて温度を表示し、温度に応じて背景色が変わる温度計を作成してください。

### 問題4: パスワードチェッカー
キーボード入力でパスワードを入力し、正しいパスワードかチェックするプログラムを作成してください。

### 問題5: 簡単な電卓
2つの数値と演算子を選んで計算結果を表示する電卓を作成してください。

## 解答

### 解答1: 信号機シミュレーション

```javascript
let currentLight = "red";  // "red", "yellow", "green"
let timer = 0;
let redDuration = 180;     // 3秒（60fps × 3）
let yellowDuration = 60;   // 1秒
let greenDuration = 120;   // 2秒

function setup() {
    createCanvas(400, 500);
}

function draw() {
    background(100);

    // 信号機の本体
    fill(30);
    rect(150, 50, 100, 300, 10);

    // 赤信号
    if (currentLight === "red") {
        fill(255, 0, 0);
    } else {
        fill(100, 0, 0);
    }
    circle(200, 120, 60);

    // 黄信号
    if (currentLight === "yellow") {
        fill(255, 255, 0);
    } else {
        fill(100, 100, 0);
    }
    circle(200, 200, 60);

    // 青信号
    if (currentLight === "green") {
        fill(0, 255, 0);
    } else {
        fill(0, 100, 0);
    }
    circle(200, 280, 60);

    // タイマーを更新
    timer++;

    // 信号の切り替え
    if (currentLight === "red" && timer >= redDuration) {
        currentLight = "green";
        timer = 0;
    } else if (currentLight === "green" && timer >= greenDuration) {
        currentLight = "yellow";
        timer = 0;
    } else if (currentLight === "yellow" && timer >= yellowDuration) {
        currentLight = "red";
        timer = 0;
    }

    // 情報表示
    fill(255);
    textAlign(CENTER);
    text("現在: " + currentLight, 200, 380);
    text("タイマー: " + timer, 200, 400);

    // 歩行者用表示
    let canWalk = currentLight === "red";
    fill(canWalk ? color(0, 255, 0) : color(255, 0, 0));
    text(canWalk ? "歩行可" : "歩行不可", 200, 450);
}
```

### 解答2: じゃんけんゲーム

```javascript
let playerChoice = "";
let computerChoice = "";
let result = "";
let playerScore = 0;
let computerScore = 0;

function setup() {
    createCanvas(600, 400);
}

function draw() {
    background(240);

    // タイトル
    fill(0);
    textSize(24);
    textAlign(CENTER);
    text("じゃんけんゲーム", width/2, 40);

    // スコア表示
    textSize(18);
    text("あなた: " + playerScore + " - コンピュータ: " + computerScore, width/2, 70);

    // 選択ボタン
    drawButton(150, 150, "グー", "rock");
    drawButton(250, 150, "チョキ", "scissors");
    drawButton(350, 150, "パー", "paper");

    // 選択結果表示
    textSize(20);
    if (playerChoice !== "") {
        text("あなた: " + getJapanese(playerChoice), 150, 250);
    }
    if (computerChoice !== "") {
        text("COM: " + getJapanese(computerChoice), 450, 250);
    }

    // 結果表示
    if (result !== "") {
        textSize(32);
        let resultColor;
        if (result === "勝ち") {
            resultColor = color(255, 0, 0);
        } else if (result === "負け") {
            resultColor = color(0, 0, 255);
        } else {
            resultColor = color(0);
        }
        fill(resultColor);
        text(result, width/2, 320);
    }

    textAlign(LEFT);
}

function drawButton(x, y, label, choice) {
    // ボタンの描画
    fill(255);
    stroke(0);
    strokeWeight(2);
    rect(x - 40, y - 20, 80, 40);

    fill(0);
    noStroke();
    textAlign(CENTER, CENTER);
    text(label, x, y);
}

function mousePressed() {
    // ボタンクリック判定
    if (mouseY > 130 && mouseY < 170) {
        if (mouseX > 110 && mouseX < 190) {
            play("rock");
        } else if (mouseX > 210 && mouseX < 290) {
            play("scissors");
        } else if (mouseX > 310 && mouseX < 390) {
            play("paper");
        }
    }
}

function play(choice) {
    playerChoice = choice;

    // コンピュータの選択
    let choices = ["rock", "scissors", "paper"];
    computerChoice = random(choices);

    // 勝敗判定
    if (playerChoice === computerChoice) {
        result = "引き分け";
    } else if (
        (playerChoice === "rock" && computerChoice === "scissors") ||
        (playerChoice === "scissors" && computerChoice === "paper") ||
        (playerChoice === "paper" && computerChoice === "rock")
    ) {
        result = "勝ち";
        playerScore++;
    } else {
        result = "負け";
        computerScore++;
    }
}

function getJapanese(choice) {
    switch(choice) {
        case "rock": return "グー";
        case "scissors": return "チョキ";
        case "paper": return "パー";
        default: return "";
    }
}
```

### 解答3: 温度計

```javascript
let temperature = 20;
let targetTemp = 20;

function setup() {
    createCanvas(400, 500);
}

function draw() {
    // マウスY座標から温度を計算
    targetTemp = map(mouseY, 0, height, 50, -10);

    // 温度を滑らかに変更
    temperature += (targetTemp - temperature) * 0.1;

    // 背景色を温度に応じて変更
    let bgColor;
    if (temperature > 30) {
        bgColor = color(255, 100, 100);  // 暑い：赤
    } else if (temperature > 20) {
        bgColor = color(255, 200, 100);  // 暖かい：オレンジ
    } else if (temperature > 10) {
        bgColor = color(200, 255, 200);  // 涼しい：緑
    } else {
        bgColor = color(200, 200, 255);  // 寒い：青
    }
    background(bgColor);

    // 温度計の外枠
    stroke(0);
    strokeWeight(3);
    fill(255);
    rect(150, 50, 100, 350, 50);

    // 温度計の液体
    noStroke();
    let mercuryHeight = map(temperature, -10, 50, 0, 300);
    let mercuryColor;
    if (temperature > 25) {
        mercuryColor = color(255, 0, 0);
    } else if (temperature > 10) {
        mercuryColor = color(255, 150, 0);
    } else {
        mercuryColor = color(0, 100, 255);
    }
    fill(mercuryColor);
    rect(170, 350 - mercuryHeight, 60, mercuryHeight, 20);

    // 温度表示
    fill(0);
    textAlign(CENTER);
    textSize(32);
    text(temperature.toFixed(1) + "°C", 200, 450);

    // 温度の説明
    textSize(20);
    let description;
    if (temperature > 35) {
        description = "猛暑！";
    } else if (temperature > 30) {
        description = "真夏日";
    } else if (temperature > 25) {
        description = "夏日";
    } else if (temperature > 20) {
        description = "快適";
    } else if (temperature > 15) {
        description = "涼しい";
    } else if (temperature > 10) {
        description = "肌寒い";
    } else if (temperature > 5) {
        description = "寒い";
    } else {
        description = "凍える！";
    }
    text(description, 200, 480);
}
```

### 解答4: パスワードチェッカー

```javascript
let password = "p5js2024";  // 正しいパスワード
let inputText = "";
let isLocked = true;
let message = "";

function setup() {
    createCanvas(500, 300);
}

function draw() {
    background(isLocked ? color(255, 200, 200) : color(200, 255, 200));

    // タイトル
    fill(0);
    textSize(24);
    textAlign(CENTER);
    text(isLocked ? "ロック中" : "ロック解除", width/2, 50);

    // パスワード入力欄
    fill(255);
    stroke(0);
    strokeWeight(2);
    rect(100, 100, 300, 40);

    // 入力されたテキスト（マスク表示）
    fill(0);
    noStroke();
    textSize(20);
    let maskedText = "";
    for (let i = 0; i < inputText.length; i++) {
        maskedText += "*";
    }
    text(maskedText, 110, 127);

    // カーソル
    if (frameCount % 30 < 15) {
        stroke(0);
        line(110 + textWidth(maskedText), 110,
             110 + textWidth(maskedText), 130);
    }

    // メッセージ表示
    fill(0);
    noStroke();
    textSize(16);
    text(message, width/2, 180);

    // ヒント
    textSize(14);
    fill(100);
    text("ヒント: p5js + 今年", width/2, 250);
    text("Enterキーで確認", width/2, 270);

    textAlign(LEFT);
}

function keyPressed() {
    if (keyCode === ENTER) {
        // パスワード確認
        if (inputText === password) {
            isLocked = false;
            message = "パスワード正解！ロックが解除されました";
        } else {
            message = "パスワードが違います";
            inputText = "";
        }
    } else if (keyCode === BACKSPACE) {
        // 一文字削除
        if (inputText.length > 0) {
            inputText = inputText.substring(0, inputText.length - 1);
        }
    } else if (keyCode === ESCAPE) {
        // リセット
        inputText = "";
        isLocked = true;
        message = "";
    }
}

function keyTyped() {
    // 通常の文字入力
    if (key !== 'Enter') {
        inputText += key;
    }
}
```

### 解答5: 簡単な電卓

```javascript
let num1 = 0;
let num2 = 0;
let operator = "+";
let result = 0;
let currentInput = "num1";  // "num1" or "num2"

function setup() {
    createCanvas(400, 500);
}

function draw() {
    background(240);

    // タイトル
    fill(0);
    textSize(24);
    textAlign(CENTER);
    text("簡単な電卓", width/2, 40);

    // 数値入力表示
    fill(255);
    stroke(0);
    strokeWeight(2);

    // 第1数値
    rect(50, 80, 100, 40);
    fill(currentInput === "num1" ? color(255, 255, 200) : color(255));
    rect(50, 80, 100, 40);

    // 演算子
    fill(255);
    rect(175, 80, 50, 40);

    // 第2数値
    fill(currentInput === "num2" ? color(255, 255, 200) : color(255));
    rect(250, 80, 100, 40);

    // 値を表示
    fill(0);
    noStroke();
    textSize(20);
    text(num1, 100, 105);
    text(operator, 200, 105);
    text(num2, 300, 105);

    // 結果表示
    textSize(32);
    text("= " + result.toFixed(2), width/2, 170);

    // 数字ボタン
    for (let i = 0; i < 10; i++) {
        let x = 100 + (i % 3) * 70;
        let y = 220 + floor(i / 3) * 50;

        fill(255);
        stroke(0);
        rect(x, y, 60, 40);

        fill(0);
        noStroke();
        textAlign(CENTER, CENTER);
        text(i, x + 30, y + 20);
    }

    // 演算子ボタン
    let ops = ["+", "-", "*", "/"];
    for (let i = 0; i < ops.length; i++) {
        fill(200, 200, 255);
        stroke(0);
        rect(310, 220 + i * 50, 60, 40);

        fill(0);
        noStroke();
        text(ops[i], 340, 240 + i * 50);
    }

    // 計算ボタン
    fill(100, 255, 100);
    stroke(0);
    rect(150, 420, 100, 40);
    fill(0);
    noStroke();
    text("計算", 200, 440);

    textAlign(LEFT);
}

function mousePressed() {
    // 数値入力フィールド選択
    if (mouseY > 80 && mouseY < 120) {
        if (mouseX > 50 && mouseX < 150) {
            currentInput = "num1";
        } else if (mouseX > 250 && mouseX < 350) {
            currentInput = "num2";
        }
    }

    // 数字ボタン
    for (let i = 0; i < 10; i++) {
        let x = 100 + (i % 3) * 70;
        let y = 220 + floor(i / 3) * 50;

        if (mouseX > x && mouseX < x + 60 &&
            mouseY > y && mouseY < y + 40) {
            if (currentInput === "num1") {
                num1 = num1 * 10 + i;
            } else {
                num2 = num2 * 10 + i;
            }
        }
    }

    // 演算子ボタン
    let ops = ["+", "-", "*", "/"];
    for (let i = 0; i < ops.length; i++) {
        if (mouseX > 310 && mouseX < 370 &&
            mouseY > 220 + i * 50 && mouseY < 260 + i * 50) {
            operator = ops[i];
        }
    }

    // 計算ボタン
    if (mouseX > 150 && mouseX < 250 &&
        mouseY > 420 && mouseY < 460) {
        calculate();
    }
}

function calculate() {
    switch(operator) {
        case "+":
            result = num1 + num2;
            break;
        case "-":
            result = num1 - num2;
            break;
        case "*":
            result = num1 * num2;
            break;
        case "/":
            result = num2 !== 0 ? num1 / num2 : 0;
            break;
    }
}

function keyPressed() {
    // Cキーでクリア
    if (key === 'c' || key === 'C') {
        num1 = 0;
        num2 = 0;
        result = 0;
    }
}
```

## まとめ

第6章では、変数と条件分岐について学びました：

- 変数の宣言と使用方法
- 様々なデータ型（数値、文字列、真偽値、配列、オブジェクト）
- if文とelse文による条件分岐
- switch文による複数条件の処理
- 論理演算子（AND、OR、NOT）の使い方
- 三項演算子による簡潔な条件式
- スコープと変数の寿命

これらの基礎知識により、プログラムの流れを制御し、より複雑な動作を実現できるようになります。次の章では、繰り返し処理について学びます。