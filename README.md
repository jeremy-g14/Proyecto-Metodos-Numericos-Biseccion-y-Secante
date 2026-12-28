<!DOCTYPE html>
<html lang="es">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Métodos Numéricos: Bisección y Secante</title>
  <style>
    :root {
      --bg: #0f1410;
      --card: #171f18;
      --text: #e7efe8;
      --muted: #9fb0a2;
      --accent: #639922;
      --border: #28362a;
      --mono: ui-monospace, SFMono-Regular, Menlo, Consolas, monospace;
      --sans: system-ui, -apple-system, sans-serif;
    }
    * { box-sizing: border-box; }
    body {
      margin: 0;
      background: var(--bg);
      color: var(--text);
      font-family: var(--sans);
      line-height: 1.55;
    }
    main {
      max-width: 720px;
      margin: 0 auto;
      padding: 3rem 1.25rem;
    }
    h1 { margin: 0 0 0.5rem; font-size: 1.85rem; }
    h2 { margin: 2rem 0 0.65rem; font-size: 1.15rem; color: var(--accent); }
    p { margin: 0 0 0.75rem; color: var(--muted); }
    ul { margin: 0; padding-left: 1.25rem; color: var(--muted); }
    li { margin-bottom: 0.3rem; }
    pre {
      margin: 0.5rem 0 1rem;
      padding: 0.9rem 1rem;
      background: var(--card);
      border: 1px solid var(--border);
      border-radius: 8px;
      font-family: var(--mono);
      font-size: 0.9rem;
      overflow-x: auto;
    }
    .meta {
      display: flex;
      flex-wrap: wrap;
      gap: 0.5rem;
      margin-top: 0.75rem;
    }
    .meta span {
      font-family: var(--mono);
      font-size: 0.82rem;
      background: var(--card);
      border: 1px solid var(--border);
      padding: 0.25rem 0.6rem;
      border-radius: 6px;
    }
  </style>
</head>
<body>
  <main>
    <h1>Métodos Numéricos: Bisección y Secante</h1>
    <p>
      Aplicación web para calcular raíces de funciones mediante los métodos de
      <strong>Bisección</strong> y <strong>Secante</strong>, con tabla de iteraciones,
      error final y copia rápida del resultado.
    </p>
    <div class="meta">
      <span>Reflex</span>
      <span>httpx</span>
      <span>API REST</span>
    </div>

    <h2>Estructura del proyecto</h2>
    <pre>metodos-numericos/
├── backend/
├── frontend/
├── README.md
└── .gitignore</pre>

    <h2>Ejecutar el proyecto</h2>
    <p>Backend:</p>
    <pre>http://127.0.0.1:8000</pre>
    <p>Frontend:</p>
    <pre>reflex run</pre>

    <h2>Endpoints</h2>
    <ul>
      <li><code>POST /biseccion</code></li>
      <li><code>POST /secante</code></li>
      <li><code>GET /</code> (estado del backend)</li>
    </ul>
  </main>
</body>
</html>
