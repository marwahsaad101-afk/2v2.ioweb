# 2v2.ioweb
google.com
<!doctype html>
<html>
  <head>
    <meta charset="utf-8" />
    <title>2v2 Starter</title>
    <meta name="viewport" content="width=device-width, initial-scale=1" />
    <script src="https://cdn.jsdelivr.net/npm/phaser@3.80.1/dist/phaser.min.js"></script>
    <style>
      body { margin: 0; background: #111; }
      canvas { display: block; margin: 0 auto; }
    </style>
  </head>
  <body>
    <script>
      const config = {
        type: Phaser.AUTO,
        width: 960,
        height: 540,
        backgroundColor: "#1a1a1a",
        physics: { default: "arcade", arcade: { debug: false } },
        scene: { preload, create, update }
      };

      const game = new Phaser.Game(config);

      let player, cursors, keys, bullets, lastShot = 0;

      function preload() {
        // no assets needed for this starter
      }

      function create() {
        // Player (a circle-like block)
        player = this.add.rectangle(480, 270, 28, 28, 0x00ff88);
        this.physics.add.existing(player);
        player.body.setCollideWorldBounds(true);

        // Bullet group
        bullets = this.physics.add.group({
          classType: Phaser.GameObjects.Rectangle,
          runChildUpdate: true
        });

        // Inputs
        cursors = this.input.keyboard.createCursorKeys();
        keys = this.input.keyboard.addKeys("W,A,S,D,SPACE");

        // Aim with mouse
        this.input.on("pointerdown", () => shoot.call(this));
      }

      function update(time) {
        const speed = 220;

        // Movement (WASD + arrows)
        const left = cursors.left.isDown || keys.A.isDown;
        const right = cursors.right.isDown || keys.D.isDown;
        const up = cursors.up.isDown || keys.W.isDown;
        const down = cursors.down.isDown || keys.S.isDown;

        player.body.setVelocity(0);

        if (left) player.body.setVelocityX(-speed);
        if (right) player.body.setVelocityX(speed);
        if (up) player.body.setVelocityY(-speed);
        if (down) player.body.setVelocityY(speed);

        // Normalize diagonal movement
        player.body.velocity.normalize().scale(speed);

        // Space to shoot too
        if (keys.SPACE.isDown) shoot.call(this, time);

        // Rotate player to face mouse (simple visual)
        const p = this.input.activePointer;
        const angle = Phaser.Math.Angle.Between(player.x, player.y, p.worldX, p.worldY);
        player.rotation = angle;
      }

      function shoot(time = 0) {
        const now = time || this.time.now;
        if (now - lastShot < 180) return; // fire rate
        lastShot = now;

        const p = this.input.activePointer;
        const angle = Phaser.Math.Angle.Between(player.x, player.y, p.worldX, p.worldY);

        const bullet = this.add.rectangle(player.x, player.y, 10, 4, 0xffe066);
        this.physics.add.existing(bullet);
        bullet.body.setAllowGravity(false);

        const bulletSpeed = 520;
        bullet.body.setVelocity(
          Math.cos(angle) * bulletSpeed,
          Math.sin(angle) * bulletSpeed
        );

        // Delete bullet after 1.2s
        this.time.delayedCall(1200, () => bullet.destroy());
      }
    </script>
  </body>
</html>
