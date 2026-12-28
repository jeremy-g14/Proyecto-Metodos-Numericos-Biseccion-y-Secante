<!DOCTYPE html>
<html lang="es">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Métodos Numéricos (Reflex) · Documentación</title>
  <style>
    :root {
      --bg-deep: #060e04;
      --bg-dark: #0a1208;
      --bg-mid: #0d1a0a;
      --bg-panel: #0f2a08;
      --border: #1e3810;
      --border-2: #2a4a1a;
      --green-lt: #97C459;
      --green-mid: #639922;
      --green-dk: #3B6D11;
      --text-pri: #eaf3de;
      --text-sec: #9FE1CB;
      --text-mut: #5a8a3a;
      --mono: ui-monospace, SFMono-Regular, Menlo, Monaco, Consolas, monospace;
      --sans: system-ui, -apple-system, "Segoe UI", Roboto, Ubuntu, sans-serif;
    }

    * { box-sizing: border-box; }

    html, body {
      margin: 0;
      padding: 0;
      background: var(--bg-deep);
      color: var(--text-pri);
      font-family: var(--sans);
      line-height: 1.65;
    }

    #particles-canvas {
      position: fixed;
      inset: 0;
      width: 100vw;
      height: 100vh;
      pointer-events: none;
      z-index: 0;
    }

    .page {
      position: relative;
      z-index: 1;
      max-width: 1040px;
      margin: 0 auto;
      padding: 2.25rem 1.25rem 4rem;
    }

    header {
      background: var(--bg-dark);
      border: 0.5px solid var(--border-2);
      border-radius: 14px;
      padding: 1.5rem 1.75rem;
      margin-bottom: 1.5rem;
    }

    .eyebrow {
      display: inline-flex;
      align-items: center;
      gap: 8px;
      background: var(--bg-panel);
      border: 0.5px solid var(--green-dk);
      color: var(--green-lt);
      font-size: 12px;
      padding: 4px 12px;
      border-radius: 999px;
      margin-bottom: 0.85rem;
    }

    .dot {
      width: 7px;
      height: 7px;
      border-radius: 50%;
      background: var(--green-mid);
    }

    h1 {
      margin: 0 0 0.5rem;
      font-size: clamp(1.6rem, 3.2vw, 2.25rem);
      font-weight: 600;
      letter-spacing: -0.02em;
    }

    .lead {
      margin: 0 0 1rem;
      color: var(--text-sec);
      max-width: 72ch;
    }

    .badges {
      display: flex;
      flex-wrap: wrap;
      gap: 8px;
    }

    .badge {
      font-family: var(--mono);
      font-size: 12px;
      color: var(--green-lt);
      background: var(--bg-mid);
      border: 0.5px solid var(--border-2);
      padding: 4px 10px;
      border-radius: 8px;
    }

    .grid-2 {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(290px, 1fr));
      gap: 1rem;
      margin-bottom: 1.5rem;
    }

    section {
      background: var(--bg-dark);
      border: 0.5px solid var(--border);
      border-radius: 12px;
      padding: 1.35rem 1.5rem;
      margin-bottom: 1.25rem;
    }

    h2 {
      margin: 0 0 0.75rem;
      font-size: 1.15rem;
      color: var(--green-lt);
      font-weight: 600;
    }

    h3 {
      margin: 0 0 0.35rem;
      font-size: 0.98rem;
      color: var(--text-pri);
    }

    p { margin: 0 0 0.7rem; color: var(--text-sec); }
    p:last-child { margin-bottom: 0; }

    ul {
      margin: 0.4rem 0 0;
      padding-left: 1.2rem;
      color: var(--text-sec);
    }

    li { margin-bottom: 0.35rem; }

    code {
      font-family: var(--mono);
      font-size: 0.9em;
      color: var(--green-lt);
      background: var(--bg-mid);
      padding: 1px 6px;
      border-radius: 5px;
      border: 0.5px solid var(--border);
    }

    pre {
      margin: 0;
      background: var(--bg-deep);
      border: 0.5px solid var(--border-2);
      border-radius: 10px;
      padding: 1rem 1.15rem;
      overflow-x: auto;
      font-family: var(--mono);
      font-size: 12.5px;
      color: var(--text-pri);
    }

    table {
      width: 100%;
      border-collapse: collapse;
      font-size: 13px;
    }

    th, td {
      text-align: left;
      padding: 9px 12px;
      border-bottom: 0.5px solid var(--border);
    }

    th {
      background: var(--bg-panel);
      color: var(--green-lt);
      font-size: 11px;
      text-transform: uppercase;
      letter-spacing: 0.06em;
    }

    td { color: var(--text-sec); }
    td.mono { font-family: var(--mono); color: var(--green-lt); }

    .swatch-row {
      display: flex;
      flex-wrap: wrap;
      gap: 8px;
      margin-top: 0.6rem;
    }

    .swatch {
      display: inline-flex;
      align-items: center;
      gap: 8px;
      background: var(--bg-mid);
      border: 0.5px solid var(--border);
      border-radius: 8px;
      padding: 5px 10px;
      font-family: var(--mono);
      font-size: 11.5px;
      color: var(--text-pri);
    }

    .swatch i {
      width: 14px;
      height: 14px;
      border-radius: 4px;
      display: inline-block;
      border: 0.5px solid rgba(255,255,255,0.2);
    }

    .note {
      background: var(--bg-mid);
      border-left: 2px solid var(--green-mid);
      border-radius: 0 8px 8px 0;
      padding: 0.8rem 1rem;
      margin-top: 0.75rem;
      font-size: 13px;
      color: var(--text-sec);
    }

    footer {
      text-align: center;
      color: var(--text-mut);
      font-size: 12.5px;
      margin-top: 1.5rem;
    }
  </style>
</head>
<body>
  <canvas id="particles-canvas"></canvas>

  <main class="page">
    <header>
      <div class="eyebrow"><span class="dot"></span> Documentación del Proyecto · Reflex + HTTPX</div>
      <h1>Calculadora de Métodos Numéricos</h1>
      <p class="lead">
        Interfaz web desarrollada en <strong>Python con Reflex</strong> para resolver ecuaciones no lineales mediante
        los métodos de <strong>Bisección</strong> y <strong>Secante</strong>, consumiendo una API REST local en
        <code>http://127.0.0.1:8000</code> y mostrando métricas, mensajes y tablas de iteraciones.
      </p>
      <div class="badges">
        <span class="badge">Python</span>
        <span class="badge">Reflex</span>
        <span class="badge">httpx (Async)</span>
        <span class="badge">Bisección</span>
        <span class="badge">Secante</span>
        <span class="badge">Canvas Particles</span>
      </div>
    </header>

    <div class="grid-2">
      <section>
        <h2>Arquitectura</h2>
        <ul>
          <li><strong>Frontend (<code>rx.State</code>):</strong> administra parámetros de entrada, pestaña activa (<code>biseccion</code> / <code>secante</code>), estados de carga, errores de UI y resultados.</li>
          <li><strong>Cliente HTTP:</strong> <code>httpx.AsyncClient</code> verifica el estado en <code>GET /</code> y envía cálculos vía <code>POST /biseccion</code> y <code>POST /secante</code>.</li>
          <li><strong>UI &amp; Animaciones:</strong> componentes reutilizables (<code>field</code>, <code>metric</code>, <code>tabla_section</code>), CSS de transición y canvas con iconos matemáticos/agrícolas.</li>
        </ul>
      </section>

      <section>
        <h2>Endpoints Esperados</h2>
        <table>
          <thead>
            <tr>
              <th>Método &amp; Ruta</th>
              <th>Payload clave</th>
            </tr>
          </thead>
          <tbody>
            <tr>
              <td class="mono">GET /</td>
              <td>Healthcheck (HTTP 200)</td>
            </tr>
            <tr>
              <td class="mono">POST /biseccion</td>
              <td class="mono">funcion, a, b, tolerancia, max_iteraciones</td>
            </tr>
            <tr>
              <td class="mono">POST /secante</td>
              <td class="mono">funcion, x0, x1, tolerancia, max_iteraciones</td>
            </tr>
          </tbody>
        </table>
      </section>
    </div>

    <section>
      <h2>Estructura del Código</h2>
      <table>
        <thead>
          <tr>
            <th>Bloque</th>
            <th>Responsabilidad</th>
          </tr>
        </thead>
        <tbody>
          <tr>
            <td class="mono">State</td>
            <td>Estado reactivo, setters, <code>verificar_backend()</code>, <code>calcular_biseccion()</code> y <code>calcular_secante()</code>.</td>
          </tr>
          <tr>
            <td class="mono">GLOBAL_CSS / PARTICLES_JS</td>
            <td>Fondo oscuro, animaciones (<code>pulse</code>, <code>fadeSlideIn</code>, <code>rowIn</code>) y malla de partículas con líneas de conexión.</td>
          </tr>
          <tr>
            <td class="mono">panel_biseccion / panel_secante</td>
            <td>Sidebar de parámetros + panel principal con indicador de convergencia, 3 métricas, copia al portapapeles y tabla.</td>
          </tr>
          <tr>
            <td class="mono">index()</td>
            <td>Topbar con <code>/UP-logo.png</code>, estado del backend y montaje de la aplicación.</td>
          </tr>
        </tbody>
      </table>

      <div class="swatch-row" aria-label="Paleta de colores">
        <span class="swatch"><i style="background:#060e04"></i>BG_DEEP #060e04</span>
        <span class="swatch"><i style="background:#0a1208"></i>BG_DARK #0a1208</span>
        <span class="swatch"><i style="background:#0f2a08"></i>BG_PANEL #0f2a08</span>
        <span class="swatch"><i style="background:#639922"></i>GREEN_MID #639922</span>
        <span class="swatch"><i style="background:#97C459"></i>GREEN_LT #97C459</span>
        <span class="swatch"><i style="background:#9FE1CB"></i>TEXT_SEC #9FE1CB</span>
      </div>
    </section>

    <section>
      <h2>Ejecución Local</h2>
      <pre><code># 1. Levantar el backend en http://127.0.0.1:8000 (FastAPI u otro servidor compatible)
# 2. Instalar dependencias del frontend
pip install reflex httpx

# 3. Ejecutar Reflex
reflex run</code></pre>
      <div class="note">
        <strong>Notas de revisión detectadas en el código:</strong> el bloque <code>mensaje_box</code> y
        <code>TYPEWRITER_JS</code> están definidos como utilidades, pero los paneles actuales renderizan
        <code>State.mensaje</code> / <code>State.mensaje_sec</code> con <code>rx.set_clipboard</code>; además,
        <code>verificar_backend()</code> usa un <code>except:</code> genérico y asume que el backend corre en
        <code>127.0.0.1:8000</code>.
      </div>
    </section>

    <footer>
      Métodos Numéricos · Documentación HTML estática para repositorio GitHub
    </footer>
  </main>

  <script>
    (function () {
      const canvas = document.getElementById("particles-canvas");
      const ctx = canvas.getContext("2d");
      let w = 0, h = 0;

      function resize() {
        w = canvas.width = window.innerWidth;
        h = canvas.height = window.innerHeight;
      }
      resize();
      window.addEventListener("resize", resize);

      const cols = 4, rows = 4;
      const particles = [];
      for (let r = 0; r < rows; r++) {
        for (let c = 0; c < cols; c++) {
          particles.push({
            x: (c + 0.2 + Math.random() * 0.6) * (w / cols),
            y: (r + 0.2 + Math.random() * 0.6) * (h / rows),
            vx: (Math.random() - 0.5) * 0.28,
            vy: (Math.random() - 0.5) * 0.28,
            radius: 2 + Math.random() * 2.2
          });
        }
      }

      function frame() {
        ctx.clearRect(0, 0, w, h);
        for (let i = 0; i < particles.length; i++) {
          const a = particles[i];
          for (let j = i + 1; j < particles.length; j++) {
            const b = particles[j];
            const dist = Math.hypot(a.x - b.x, a.y - b.y);
            if (dist < 160) {
              ctx.strokeStyle = `rgba(99, 153, 34, ${0.14 * (1 - dist / 160)})`;
              ctx.lineWidth = 0.7;
              ctx.beginPath();
              ctx.moveTo(a.x, a.y);
              ctx.lineTo(b.x, b.y);
              ctx.stroke();
            }
          }
          ctx.fillStyle = "rgba(151, 196, 89, 0.35)";
          ctx.beginPath();
          ctx.arc(a.x, a.y, a.radius, 0, Math.PI * 2);
          ctx.fill();

          a.x += a.vx;
          a.y += a.vy;
          if (a.x < 0 || a.x > w) a.vx *= -1;
          if (a.y < 0 || a.y > h) a.vy *= -1;
        }
        requestAnimationFrame(frame);
      }
      frame();
    })();
  </script>
</body>
</html>
