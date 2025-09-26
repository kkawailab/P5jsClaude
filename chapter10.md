# 第10章: クラスとオブジェクト指向

## はじめに

この章では、JavaScriptのクラスを使ったオブジェクト指向プログラミングについて学びます。クラスを使うことで、より構造化され、保守しやすいコードを書くことができます。

## クラスの基本概念

### クラスとは

クラスは、オブジェクトを作成するためのテンプレート（設計図）です。同じ性質を持つ複数のオブジェクトを効率的に作成できます。

### サンプルコード1: 基本的なクラス

```javascript
// パーティクルクラスの定義
class Particle {
    // コンストラクタ（初期化メソッド）
    constructor(x, y) {
        this.x = x;
        this.y = y;
        this.vx = random(-2, 2);
        this.vy = random(-4, -1);
        this.size = random(10, 30);
        this.color = color(random(255), random(255), random(255));
        this.lifespan = 255;
    }

    // 更新メソッド
    update() {
        this.x += this.vx;
        this.y += this.vy;
        this.vy += 0.1;  // 重力
        this.lifespan -= 2;
    }

    // 描画メソッド
    display() {
        let alpha = map(this.lifespan, 0, 255, 0, 255);
        fill(red(this.color), green(this.color), blue(this.color), alpha);
        noStroke();
        circle(this.x, this.y, this.size);
    }

    // 寿命チェックメソッド
    isDead() {
        return this.lifespan < 0;
    }

    // 跳ね返りメソッド
    bounce() {
        if (this.x < this.size/2 || this.x > width - this.size/2) {
            this.vx *= -0.8;
            this.x = constrain(this.x, this.size/2, width - this.size/2);
        }
        if (this.y > height - this.size/2) {
            this.vy *= -0.8;
            this.y = height - this.size/2;
        }
    }
}

// メインプログラム
let particles = [];

function setup() {
    createCanvas(600, 400);
}

function draw() {
    background(0, 25);

    // パーティクルの更新と描画
    for (let i = particles.length - 1; i >= 0; i--) {
        let p = particles[i];
        p.update();
        p.bounce();
        p.display();

        // 寿命が尽きたら削除
        if (p.isDead()) {
            particles.splice(i, 1);
        }
    }

    // 情報表示
    fill(255);
    text("パーティクル数: " + particles.length, 10, 20);
    text("クリックで新しいパーティクルを生成", 10, 40);
}

function mousePressed() {
    // 新しいパーティクルを生成
    for (let i = 0; i < 5; i++) {
        particles.push(new Particle(mouseX, mouseY));
    }
}
```

## コンストラクタとメソッド

### サンプルコード2: ボールクラスの実装

```javascript
// ボールクラス
class Ball {
    constructor(x, y, r) {
        // プロパティの初期化
        this.position = createVector(x, y);
        this.velocity = createVector(random(-5, 5), random(-5, 5));
        this.acceleration = createVector(0, 0);
        this.radius = r;
        this.mass = r * 0.1;  // 半径に基づく質量
        this.color = color(random(100, 255), random(100, 255), random(100, 255));
        this.trail = [];  // 軌跡を保存
        this.maxTrailLength = 20;
    }

    // 力を加えるメソッド
    applyForce(force) {
        // F = ma から a = F/m
        let f = p5.Vector.div(force, this.mass);
        this.acceleration.add(f);
    }

    // 位置を更新
    update() {
        // 軌跡を記録
        this.trail.push(this.position.copy());
        if (this.trail.length > this.maxTrailLength) {
            this.trail.shift();
        }

        // 物理演算
        this.velocity.add(this.acceleration);
        this.velocity.limit(10);  // 最大速度制限
        this.position.add(this.velocity);
        this.acceleration.mult(0);  // 加速度をリセット
    }

    // 境界での跳ね返り
    checkEdges() {
        if (this.position.x - this.radius < 0) {
            this.position.x = this.radius;
            this.velocity.x *= -0.9;  // 減衰
        } else if (this.position.x + this.radius > width) {
            this.position.x = width - this.radius;
            this.velocity.x *= -0.9;
        }

        if (this.position.y - this.radius < 0) {
            this.position.y = this.radius;
            this.velocity.y *= -0.9;
        } else if (this.position.y + this.radius > height) {
            this.position.y = height - this.radius;
            this.velocity.y *= -0.9;
        }
    }

    // 他のボールとの衝突判定
    checkCollision(other) {
        let distance = p5.Vector.dist(this.position, other.position);
        let minDistance = this.radius + other.radius;

        if (distance < minDistance) {
            // 衝突時の処理
            let normal = p5.Vector.sub(other.position, this.position);
            normal.normalize();

            // 位置を修正
            let overlap = minDistance - distance;
            let correction = p5.Vector.mult(normal, overlap * 0.5);
            this.position.sub(correction);
            other.position.add(correction);

            // 速度を交換（簡易版）
            let relativeVelocity = p5.Vector.sub(other.velocity, this.velocity);
            let speed = relativeVelocity.dot(normal);

            if (speed < 0) return;

            let impulse = 2 * speed / (this.mass + other.mass);
            this.velocity.add(p5.Vector.mult(normal, impulse * other.mass));
            other.velocity.sub(p5.Vector.mult(normal, impulse * this.mass));
        }
    }

    // 描画
    display() {
        // 軌跡を描画
        noFill();
        stroke(red(this.color), green(this.color), blue(this.color), 50);
        strokeWeight(2);
        beginShape();
        for (let point of this.trail) {
            vertex(point.x, point.y);
        }
        endShape();

        // ボール本体を描画
        fill(this.color);
        noStroke();
        circle(this.position.x, this.position.y, this.radius * 2);

        // ハイライト
        fill(255, 255, 255, 100);
        circle(
            this.position.x - this.radius * 0.3,
            this.position.y - this.radius * 0.3,
            this.radius * 0.6
        );
    }
}

// メインプログラム
let balls = [];
let gravity;

function setup() {
    createCanvas(600, 400);
    gravity = createVector(0, 0.2);

    // 初期ボールを作成
    for (let i = 0; i < 5; i++) {
        balls.push(new Ball(random(width), random(height/2), random(15, 40)));
    }
}

function draw() {
    background(240);

    // すべてのボールを処理
    for (let ball of balls) {
        // 重力を適用
        ball.applyForce(gravity);

        // 風力（マウス位置に応じて）
        if (mouseIsPressed) {
            let wind = createVector((mouseX - width/2) * 0.001, 0);
            ball.applyForce(wind);
        }

        ball.update();
        ball.checkEdges();
    }

    // ボール同士の衝突判定
    for (let i = 0; i < balls.length; i++) {
        for (let j = i + 1; j < balls.length; j++) {
            balls[i].checkCollision(balls[j]);
        }
    }

    // ボールを描画
    for (let ball of balls) {
        ball.display();
    }

    // 情報表示
    fill(0);
    text("ボール数: " + balls.length, 10, 20);
    text("マウスドラッグで風を起こす", 10, 40);
    text("クリックで新しいボールを追加", 10, 60);
}

function mouseClicked() {
    // 新しいボールを追加
    if (balls.length < 20) {
        balls.push(new Ball(mouseX, mouseY, random(15, 40)));
    }
}
```

## 継承の仕組み

### サンプルコード3: 継承を使った敵キャラクター

```javascript
// 基本的なキャラクタークラス
class Character {
    constructor(x, y) {
        this.position = createVector(x, y);
        this.velocity = createVector(0, 0);
        this.size = 30;
        this.health = 100;
        this.maxHealth = 100;
        this.speed = 2;
    }

    move() {
        this.position.add(this.velocity);
        this.constrainToScreen();
    }

    constrainToScreen() {
        this.position.x = constrain(this.position.x, this.size/2, width - this.size/2);
        this.position.y = constrain(this.position.y, this.size/2, height - this.size/2);
    }

    takeDamage(amount) {
        this.health = max(0, this.health - amount);
    }

    isAlive() {
        return this.health > 0;
    }

    displayHealthBar() {
        // 体力バーの背景
        fill(100);
        rect(this.position.x - 20, this.position.y - this.size - 10, 40, 5);

        // 体力バー
        let healthWidth = map(this.health, 0, this.maxHealth, 0, 40);
        fill(0, 255, 0);
        rect(this.position.x - 20, this.position.y - this.size - 10, healthWidth, 5);
    }
}

// プレイヤークラス（Characterを継承）
class Player extends Character {
    constructor(x, y) {
        super(x, y);  // 親クラスのコンストラクタを呼び出す
        this.color = color(0, 150, 255);
        this.bullets = [];
        this.fireRate = 10;
        this.fireCounter = 0;
    }

    update() {
        // キーボード入力で移動
        this.velocity.set(0, 0);

        if (keyIsDown(LEFT_ARROW)) this.velocity.x = -this.speed;
        if (keyIsDown(RIGHT_ARROW)) this.velocity.x = this.speed;
        if (keyIsDown(UP_ARROW)) this.velocity.y = -this.speed;
        if (keyIsDown(DOWN_ARROW)) this.velocity.y = this.speed;

        this.move();

        // 弾を更新
        this.updateBullets();

        // 発射カウンター更新
        if (this.fireCounter > 0) this.fireCounter--;
    }

    fire(targetX, targetY) {
        if (this.fireCounter <= 0) {
            let angle = atan2(targetY - this.position.y, targetX - this.position.x);
            this.bullets.push({
                position: this.position.copy(),
                velocity: createVector(cos(angle) * 10, sin(angle) * 10),
                size: 5
            });
            this.fireCounter = this.fireRate;
        }
    }

    updateBullets() {
        for (let i = this.bullets.length - 1; i >= 0; i--) {
            let bullet = this.bullets[i];
            bullet.position.add(bullet.velocity);

            // 画面外の弾を削除
            if (bullet.position.x < 0 || bullet.position.x > width ||
                bullet.position.y < 0 || bullet.position.y > height) {
                this.bullets.splice(i, 1);
            }
        }
    }

    display() {
        // プレイヤーを描画
        fill(this.color);
        noStroke();
        circle(this.position.x, this.position.y, this.size);

        // 目を描画
        fill(255);
        circle(this.position.x - 5, this.position.y - 5, 8);
        circle(this.position.x + 5, this.position.y - 5, 8);
        fill(0);
        circle(this.position.x - 5, this.position.y - 5, 4);
        circle(this.position.x + 5, this.position.y - 5, 4);

        // 弾を描画
        fill(255, 255, 0);
        for (let bullet of this.bullets) {
            circle(bullet.position.x, bullet.position.y, bullet.size);
        }

        // 体力バー
        this.displayHealthBar();
    }
}

// 敵クラス（Characterを継承）
class Enemy extends Character {
    constructor(x, y, type) {
        super(x, y);
        this.type = type;
        this.setupByType();
    }

    setupByType() {
        switch(this.type) {
            case 'normal':
                this.color = color(255, 100, 100);
                this.speed = 1;
                this.size = 25;
                this.health = 50;
                this.maxHealth = 50;
                break;
            case 'fast':
                this.color = color(255, 200, 0);
                this.speed = 3;
                this.size = 20;
                this.health = 30;
                this.maxHealth = 30;
                break;
            case 'tank':
                this.color = color(150, 50, 50);
                this.speed = 0.5;
                this.size = 40;
                this.health = 150;
                this.maxHealth = 150;
                break;
        }
    }

    update(target) {
        // ターゲットに向かって移動
        let direction = p5.Vector.sub(target.position, this.position);
        direction.normalize();
        this.velocity = p5.Vector.mult(direction, this.speed);

        this.move();
    }

    display() {
        // 敵を描画
        fill(this.color);
        noStroke();

        if (this.type === 'normal') {
            circle(this.position.x, this.position.y, this.size);
        } else if (this.type === 'fast') {
            // 三角形で表現
            push();
            translate(this.position.x, this.position.y);
            rotate(this.velocity.heading() + PI/2);
            triangle(-this.size/2, this.size/2, this.size/2, this.size/2, 0, -this.size/2);
            pop();
        } else if (this.type === 'tank') {
            // 四角形で表現
            rectMode(CENTER);
            rect(this.position.x, this.position.y, this.size, this.size);
        }

        // 体力バー
        this.displayHealthBar();
    }

    checkBulletHit(bullets) {
        for (let i = bullets.length - 1; i >= 0; i--) {
            let bullet = bullets[i];
            let d = p5.Vector.dist(this.position, bullet.position);

            if (d < this.size/2 + bullet.size/2) {
                this.takeDamage(10);
                bullets.splice(i, 1);
                return true;
            }
        }
        return false;
    }
}

// ゲームマネージャークラス
class GameManager {
    constructor() {
        this.player = new Player(width/2, height/2);
        this.enemies = [];
        this.score = 0;
        this.wave = 1;
        this.enemiesPerWave = 3;
    }

    spawnEnemies() {
        for (let i = 0; i < this.enemiesPerWave; i++) {
            let side = floor(random(4));
            let x, y;

            switch(side) {
                case 0: x = random(width); y = 0; break;
                case 1: x = width; y = random(height); break;
                case 2: x = random(width); y = height; break;
                case 3: x = 0; y = random(height); break;
            }

            let types = ['normal', 'fast', 'tank'];
            let type = random(types);
            this.enemies.push(new Enemy(x, y, type));
        }
    }

    update() {
        // プレイヤーを更新
        this.player.update();

        // 敵を更新
        for (let i = this.enemies.length - 1; i >= 0; i--) {
            let enemy = this.enemies[i];
            enemy.update(this.player);

            // 弾との衝突判定
            if (enemy.checkBulletHit(this.player.bullets)) {
                if (!enemy.isAlive()) {
                    this.enemies.splice(i, 1);
                    this.score += enemy.type === 'normal' ? 10 :
                                 enemy.type === 'fast' ? 20 : 30;
                }
            }

            // プレイヤーとの衝突判定
            let d = p5.Vector.dist(enemy.position, this.player.position);
            if (d < (enemy.size + this.player.size) / 2) {
                this.player.takeDamage(1);
            }
        }

        // 次のウェーブ
        if (this.enemies.length === 0) {
            this.wave++;
            this.enemiesPerWave = min(10, this.enemiesPerWave + 1);
            this.spawnEnemies();
        }
    }

    display() {
        // 敵を描画
        for (let enemy of this.enemies) {
            enemy.display();
        }

        // プレイヤーを描画
        this.player.display();

        // UI表示
        fill(0);
        textAlign(LEFT);
        text("スコア: " + this.score, 10, 20);
        text("ウェーブ: " + this.wave, 10, 40);
        text("敵の数: " + this.enemies.length, 10, 60);
    }
}

// メインプログラム
let game;

function setup() {
    createCanvas(800, 600);
    game = new GameManager();
    game.spawnEnemies();
}

function draw() {
    background(240);

    if (game.player.isAlive()) {
        game.update();
        game.display();

        // マウスクリックで発射
        if (mouseIsPressed) {
            game.player.fire(mouseX, mouseY);
        }
    } else {
        // ゲームオーバー
        background(100);
        fill(255);
        textAlign(CENTER);
        textSize(48);
        text("GAME OVER", width/2, height/2);
        textSize(24);
        text("最終スコア: " + game.score, width/2, height/2 + 60);
        text("Rキーでリスタート", width/2, height/2 + 100);
    }
}

function keyPressed() {
    if (key === 'r' || key === 'R') {
        game = new GameManager();
        game.spawnEnemies();
    }
}
```

## 複数のオブジェクトの管理

### サンプルコード4: パーティクルシステムクラス

```javascript
// 個別のパーティクルクラス
class Particle {
    constructor(x, y, hue) {
        this.pos = createVector(x, y);
        this.vel = p5.Vector.random2D().mult(random(1, 5));
        this.acc = createVector(0, 0);
        this.size = random(5, 15);
        this.lifespan = 255;
        this.hue = hue;
        this.maxSpeed = 5;
    }

    applyForce(force) {
        this.acc.add(force);
    }

    update() {
        this.vel.add(this.acc);
        this.vel.limit(this.maxSpeed);
        this.pos.add(this.vel);
        this.acc.mult(0);
        this.lifespan -= 3;
        this.size *= 0.98;
    }

    display() {
        colorMode(HSB);
        fill(this.hue, 100, 100, this.lifespan);
        noStroke();
        circle(this.pos.x, this.pos.y, this.size);
        colorMode(RGB);
    }

    isDead() {
        return this.lifespan <= 0 || this.size < 1;
    }

    edges() {
        if (this.pos.x < 0 || this.pos.x > width) {
            this.vel.x *= -0.8;
            this.pos.x = constrain(this.pos.x, 0, width);
        }
        if (this.pos.y < 0 || this.pos.y > height) {
            this.vel.y *= -0.8;
            this.pos.y = constrain(this.pos.y, 0, height);
        }
    }
}

// パーティクルシステムクラス
class ParticleSystem {
    constructor(x, y) {
        this.origin = createVector(x, y);
        this.particles = [];
        this.hue = random(360);
        this.emitting = true;
        this.emissionRate = 3;
    }

    addParticle() {
        if (this.emitting) {
            for (let i = 0; i < this.emissionRate; i++) {
                this.particles.push(new Particle(this.origin.x, this.origin.y, this.hue));
            }
        }
    }

    applyForce(force) {
        for (let p of this.particles) {
            p.applyForce(force);
        }
    }

    applyRepeller(repeller) {
        for (let p of this.particles) {
            let force = repeller.repel(p);
            p.applyForce(force);
        }
    }

    run() {
        this.addParticle();

        for (let i = this.particles.length - 1; i >= 0; i--) {
            let p = this.particles[i];
            p.update();
            p.edges();
            p.display();

            if (p.isDead()) {
                this.particles.splice(i, 1);
            }
        }
    }

    setOrigin(x, y) {
        this.origin.set(x, y);
    }

    toggleEmitting() {
        this.emitting = !this.emitting;
    }

    isEmpty() {
        return this.particles.length === 0;
    }
}

// 反発力クラス
class Repeller {
    constructor(x, y) {
        this.position = createVector(x, y);
        this.strength = 100;
        this.radius = 50;
    }

    repel(particle) {
        let force = p5.Vector.sub(particle.pos, this.position);
        let distance = force.mag();
        distance = constrain(distance, 5, 100);

        let strength = -this.strength / (distance * distance);
        force.setMag(strength);

        return force;
    }

    display() {
        fill(50, 100);
        noStroke();
        circle(this.position.x, this.position.y, this.radius * 2);

        // 中心の十字
        stroke(255);
        strokeWeight(2);
        line(this.position.x - 10, this.position.y, this.position.x + 10, this.position.y);
        line(this.position.x, this.position.y - 10, this.position.x, this.position.y + 10);
    }

    setPosition(x, y) {
        this.position.set(x, y);
    }
}

// メインプログラム
let systems = [];
let repellers = [];
let gravity;

function setup() {
    createCanvas(800, 600);
    gravity = createVector(0, 0.1);
    colorMode(HSB);
}

function draw() {
    background(0, 20);

    // 重力と反発力を適用
    for (let system of systems) {
        system.applyForce(gravity);

        for (let repeller of repellers) {
            system.applyRepeller(repeller);
        }

        system.run();
    }

    // 反発体を描画
    for (let repeller of repellers) {
        repeller.display();
    }

    // 空のシステムを削除
    systems = systems.filter(s => !s.isEmpty() || s.emitting);

    // 情報表示
    colorMode(RGB);
    fill(255);
    text("システム数: " + systems.length, 10, 20);

    let totalParticles = systems.reduce((sum, s) => sum + s.particles.length, 0);
    text("総パーティクル数: " + totalParticles, 10, 40);
    text("クリック: 新しいシステム", 10, 60);
    text("右クリック: 反発体を設置", 10, 80);
    text("スペース: すべてクリア", 10, 100);
}

function mousePressed() {
    if (mouseButton === LEFT) {
        // 新しいパーティクルシステムを追加
        systems.push(new ParticleSystem(mouseX, mouseY));
    } else if (mouseButton === RIGHT) {
        // 反発体を追加
        repellers.push(new Repeller(mouseX, mouseY));
        return false;  // コンテキストメニューを防ぐ
    }
}

function mouseDragged() {
    // 最後のシステムの位置を更新
    if (systems.length > 0 && mouseButton === LEFT) {
        systems[systems.length - 1].setOrigin(mouseX, mouseY);
    }

    // 最も近い反発体を移動
    if (repellers.length > 0 && mouseButton === RIGHT) {
        let closest = repellers[0];
        let minDist = p5.Vector.dist(closest.position, createVector(mouseX, mouseY));

        for (let repeller of repellers) {
            let d = p5.Vector.dist(repeller.position, createVector(mouseX, mouseY));
            if (d < minDist) {
                minDist = d;
                closest = repeller;
            }
        }

        if (minDist < 100) {
            closest.setPosition(mouseX, mouseY);
        }
    }
}

function keyPressed() {
    if (key === ' ') {
        systems = [];
        repellers = [];
    }
}
```

## 練習問題

### 問題1: 車クラス
車クラスを作成し、アクセル、ブレーキ、ステアリング機能を実装してください。

### 問題2: RPGキャラクター
レベルアップシステムを持つRPGキャラクタークラスを作成してください。

### 問題3: 図形エディタ
様々な図形クラス（円、四角、三角形など）を継承で実装し、図形エディタを作成してください。

### 問題4: 物理シミュレーション
バネ、振り子などの物理オブジェクトクラスを作成してください。

### 問題5: タワーディフェンス
タワーと敵のクラスを作成し、簡単なタワーディフェンスゲームを作成してください。

## 解答

### 解答1: 車クラス

```javascript
class Car {
    constructor(x, y) {
        this.position = createVector(x, y);
        this.velocity = createVector(0, 0);
        this.acceleration = 0;
        this.angle = 0;
        this.maxSpeed = 5;
        this.maxAcceleration = 0.2;
        this.friction = 0.05;
        this.steerAngle = 0;
        this.width = 40;
        this.height = 20;
        this.color = color(random(100, 255), random(100, 255), random(100, 255));
        this.trail = [];
        this.maxTrailLength = 30;
    }

    accelerate() {
        this.acceleration = this.maxAcceleration;
    }

    brake() {
        this.acceleration = -this.maxAcceleration * 1.5;
    }

    steer(direction) {
        // direction: -1 (左), 0 (直進), 1 (右)
        this.steerAngle = direction * 0.05 * this.velocity.mag();
    }

    update() {
        // 軌跡を記録
        if (this.velocity.mag() > 0.1) {
            this.trail.push({
                x: this.position.x,
                y: this.position.y,
                angle: this.angle
            });
            if (this.trail.length > this.maxTrailLength) {
                this.trail.shift();
            }
        }

        // 加速度を速度に追加
        let force = createVector(cos(this.angle), sin(this.angle));
        force.mult(this.acceleration);
        this.velocity.add(force);

        // 摩擦を適用
        this.velocity.mult(1 - this.friction);

        // 最大速度制限
        if (this.velocity.mag() > this.maxSpeed) {
            this.velocity.setMag(this.maxSpeed);
        }

        // ステアリング
        if (this.velocity.mag() > 0.1) {
            this.angle += this.steerAngle;
            this.velocity.rotate(this.steerAngle);
        }

        // 位置を更新
        this.position.add(this.velocity);

        // 画面端で跳ね返り
        if (this.position.x < 0 || this.position.x > width) {
            this.position.x = constrain(this.position.x, 0, width);
            this.velocity.x *= -0.5;
        }
        if (this.position.y < 0 || this.position.y > height) {
            this.position.y = constrain(this.position.y, 0, height);
            this.velocity.y *= -0.5;
        }

        // リセット
        this.acceleration = 0;
        this.steerAngle = 0;
    }

    display() {
        // 軌跡を描画
        noFill();
        stroke(red(this.color), green(this.color), blue(this.color), 100);
        strokeWeight(2);
        beginShape();
        for (let point of this.trail) {
            vertex(point.x, point.y);
        }
        endShape();

        // 車を描画
        push();
        translate(this.position.x, this.position.y);
        rotate(this.angle);

        // 車体
        fill(this.color);
        noStroke();
        rectMode(CENTER);
        rect(0, 0, this.width, this.height);

        // 窓
        fill(100, 100, 200, 150);
        rect(5, 0, this.width * 0.4, this.height * 0.7);

        // タイヤ
        fill(50);
        rect(-this.width/3, -this.height/2 - 3, 10, 5);
        rect(-this.width/3, this.height/2 + 3, 10, 5);
        rect(this.width/3, -this.height/2 - 3, 10, 5);
        rect(this.width/3, this.height/2 + 3, 10, 5);

        // ヘッドライト
        if (this.velocity.mag() > 0.5) {
            fill(255, 255, 200, 150);
            triangle(
                this.width/2, -this.height/4,
                this.width/2 + 30, -this.height/2,
                this.width/2 + 30, this.height/2
            );
        }

        pop();

        // 速度メーター
        push();
        translate(this.position.x, this.position.y - 40);
        fill(0);
        textAlign(CENTER);
        textSize(10);
        text(nf(this.velocity.mag() * 20, 0, 1) + " km/h", 0, 0);
        pop();
    }
}

// 複数の車を管理
let cars = [];
let selectedCar = 0;

function setup() {
    createCanvas(800, 600);

    // 3台の車を作成
    for (let i = 0; i < 3; i++) {
        cars.push(new Car(100 + i * 200, 300));
    }
}

function draw() {
    background(240);

    // 道路を描画
    fill(100);
    noStroke();
    rect(0, 250, width, 100);

    // 車線
    stroke(255, 255, 0);
    strokeWeight(3);
    strokeCap(SQUARE);
    drawingContext.setLineDash([20, 20]);
    line(0, 300, width, 300);
    drawingContext.setLineDash([]);

    // 操作中の車を制御
    let car = cars[selectedCar];

    if (keyIsDown(UP_ARROW)) car.accelerate();
    if (keyIsDown(DOWN_ARROW)) car.brake();
    if (keyIsDown(LEFT_ARROW)) car.steer(-1);
    if (keyIsDown(RIGHT_ARROW)) car.steer(1);

    // すべての車を更新・描画
    for (let i = 0; i < cars.length; i++) {
        cars[i].update();
        cars[i].display();

        // 選択中の車を強調
        if (i === selectedCar) {
            stroke(255, 0, 0);
            strokeWeight(3);
            noFill();
            circle(cars[i].position.x, cars[i].position.y, 60);
        }
    }

    // 操作説明
    fill(0);
    noStroke();
    textAlign(LEFT);
    text("操作中の車: " + (selectedCar + 1), 10, 20);
    text("矢印キー: 運転", 10, 40);
    text("Tab: 車を切り替え", 10, 60);
}

function keyPressed() {
    if (key === 'Tab') {
        selectedCar = (selectedCar + 1) % cars.length;
    }
}
```

## まとめ

第10章では、クラスとオブジェクト指向プログラミングについて学びました：

- クラスの基本概念と定義方法
- コンストラクタとメソッドの作成
- 継承を使ったコードの再利用
- 複数のオブジェクトの効率的な管理
- 実践的なクラス設計パターン

これで、p5.jsを使ったJavaScriptプログラミングの基礎から応用まで、一通り学習しました。これらの知識を活かして、より複雑で面白い作品を作ってみてください！