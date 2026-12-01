<!DOCTYPE html>
<html lang="id">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>CODOTS Fireworks & Network Animation</title>
  <style>
    * {
      margin: 0;
      padding: 0;
      box-sizing: border-box;
    }
    html, body {
      width: 100%;
      height: 100%;
      overflow: hidden;
      background: radial-gradient(circle at center, #0c102b 0%, #050612 100%);
      font-family: 'Segoe UI', system-ui, sans-serif;
    }
    canvas {
      display: block;
      width: 100vw;
      height: 100vh;
    }
  </style>
</head>
<body>
  <canvas id="scene"></canvas>

  <script>
    const canvas = document.getElementById('scene');
    const ctx = canvas.getContext('2d');

    let width, height;
    function resize() {
      width = canvas.width = window.innerWidth;
      height = canvas.height = window.innerHeight;
      initNetwork();
    }

    const palette = [
      '#ff3b7f', '#ffbe0b', '#00f5d4',
      '#4cc9f0', '#b5179e', '#ff6b35', '#72efdd'
    ];

    // 1. Jejaring partikel/node di latar belakang
    let nodes = [];
    function initNetwork() {
      const count = Math.min(65, Math.floor((width * height) / 14000));
      nodes = Array.from({ length: count }, () => ({
        x: Math.random() * width,
        y: Math.random() * height,
        vx: (Math.random() - 0.5) * 0.7,
        vy: (Math.random() - 0.5) * 0.7,
        r: Math.random() * 2.5 + 1.5,
        color: palette[Math.floor(Math.random() * palette.length)]
      }));
    }

    function updateAndDrawNetwork() {
      for (let i = 0; i < nodes.length; i++) {
        const a = nodes[i];
        a.x += a.vx;
        a.y += a.vy;

        if (a.x < 0 || a.x > width) a.vx *= -1;
        if (a.y < 0 || a.y > height) a.vy *= -1;

        for (let j = i + 1; j < nodes.length; j++) {
          const b = nodes[j];
          const dx = a.x - b.x;
          const dy = a.y - b.y;
          const dist = Math.hypot(dx, dy);
          if (dist < 130) {
            ctx.strokeStyle = `rgba(120, 140, 255, ${(1 - dist / 130) * 0.25})`;
            ctx.lineWidth = 1;
            ctx.beginPath();
            ctx.moveTo(a.x, a.y);
            ctx.lineTo(b.x, b.y);
            ctx.stroke();
          }
        }

        ctx.fillStyle = a.color;
        ctx.beginPath();
        ctx.arc(a.x, a.y, a.r, 0, Math.PI * 2);
        ctx.fill();
      }
    }

    // 2. Kembang api
    const sparks = [];
    function spawnFirework(x, y) {
      const count = 48;
      for (let i = 0; i < count; i++) {
        const angle = (Math.PI * 2 * i) / count + (Math.random() - 0.5) * 0.15;
        const speed = Math.random() * 4.2 + 1.8;
        const color = palette[Math.floor(Math.random() * palette.length)];
        sparks.push({
          x,
          y,
          vx: Math.cos(angle) * speed,
          vy: Math.sin(angle) * speed,
          alpha: 1,
          decay: Math.random() * 0.018 + 0.012,
          color,
          size: Math.random() * 2.6 + 1.4
        });
      }
    }

    function updateAndDrawSparks() {
      for (let i = sparks.length - 1; i >= 0; i--) {
        const s = sparks[i];
        s.x += s.vx;
        s.y += s.vy;
        s.vy += 0.045; // gravitasi ringan
        s.vx *= 0.985;
        s.alpha -= s.decay;

        if (s.alpha <= 0) {
          sparks.splice(i, 1);
          continue;
        }

        ctx.save();
        ctx.globalAlpha = Math.max(0, s.alpha);
        ctx.fillStyle = s.color;
        ctx.shadowBlur = 10;
        ctx.shadowColor = s.color;
        ctx.beginPath();
        ctx.arc(s.x, s.y, s.size, 0, Math.PI * 2);
        ctx.fill();
        ctx.restore();
      }
    }

    // 3. Teks "CODOTS" warna-warni
    const word = 'CODOTS';
    let tick = 0;
    function drawCodotsText() {
      const fontSize = Math.max(36, Math.min(84, Math.floor(width / 8)));
      ctx.save();
      ctx.font = `900 ${fontSize}px 'Segoe UI', system-ui, sans-serif`;
      ctx.textAlign = 'center';
      ctx.textBaseline = 'middle';

      const letterSpacing = fontSize * 0.92;
      const totalWidth = (word.length - 1) * letterSpacing;
      const startX = width / 2 - totalWidth / 2;
      const baseY = height * 0.48;

      for (let i = 0; i < word.length; i++) {
        const char = word[i];
        const color = palette[(i + Math.floor(tick / 18)) % palette.length];
        const waveY = baseY + Math.sin(tick * 0.06 + i * 0.7) * 8;
        const x = startX + i * letterSpacing;

        ctx.fillStyle = color;
        ctx.shadowBlur = 18;
        ctx.shadowColor = color;
        ctx.fillText(char, x, waveY);
      }
      ctx.restore();
    }

    // Klik / tap layar untuk memicu ledakan kembang api tambahan
    canvas.addEventListener('pointerdown', (e) => {
      spawnFirework(e.clientX, e.clientY);
    });

    window.addEventListener('resize', resize);
    resize();

    // Kembang api otomatis berkala
    setInterval(() => {
      spawnFirework(
        width * (0.2 + Math.random() * 0.6),
        height * (0.2 + Math.random() * 0.45)
      );
    }, 950);

    function animate() {
      ctx.fillStyle = 'rgba(5, 6, 18, 0.22)';
      ctx.fillRect(0, 0, width, height);

      updateAndDrawNetwork();
      updateAndDrawSparks();
      drawCodotsText();

      tick++;
      requestAnimationFrame(animate);
    }

    animate();
  </script>
</body>
</html>
