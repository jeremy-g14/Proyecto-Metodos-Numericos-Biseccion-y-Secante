<!DOCTYPE html>
<html lang="es">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Métodos Numéricos · Reflex</title>
  <style>
    :root {
      --bg: #f6f8f5;
      --surface: #ffffff;
      --text: #152013;
      --muted: #536350;
      --border: #dfe6dc;
      --accent: #2f6d24;
      --accent-soft: #eaf4e8;
      --mono: ui-monospace, SFMono-Regular, Menlo, Monaco, Consolas, monospace;
      --sans: system-ui, -apple-system, "Segoe UI", Roboto, sans-serif;
    }

    * { box-sizing: border-box; }

    body {
      margin: 0;
      background: var(--bg);
      color: var(--text);
      font-family: var(--sans);
      line-height: 1.6;
    }

    .wrap {
      max-width: 820px;
      margin: 0 auto;
      padding: 3rem 1.25rem 4rem;
    }

    header {
      margin-bottom: 2rem;
      padding-bottom: 1.5rem;
      border-bottom: 1px solid var(--border);
    }

    .tag {
      display: inline-block;
      font-size: 12px;
      font-weight: 600;
      color: var(--accent);
      background: var(--accent-soft);
      padding: 4px 10px;
      border-radius: 999px;
      margin-bottom: 0.75rem;
    }

    h1 {
      margin: 0 0 0.5rem;
      font-size: 2rem;
      letter-spacing: -0.02em;
    }

    .subtitle {
      margin: 0;
      color: var(--muted);
      font-size: 1.02rem;
    }

    section {
      background: var(--surface);
      border: 1px solid var(--border);
      border-radius: 12px;
      padding: 1.35rem 1.5rem;
      margin-bottom: 1rem;
    }

    h2 {
      margin: 0 0 0.6rem;
      font-size: 1.05rem;
      color: var(--text);
    }

    p {
      margin: 0;
      color: var(--muted);
    }

    .pills {
      display: flex;
      flex-wrap: wrap;
      gap: 8px;
      margin-top: 0.4rem;
    }

    .pill {
      font-family: var(--mono);
      font-size: 12.5px;
      color: var(--text);
      background: var(--bg);
      border: 1px solid var(--border);
      padding: 5px 10px;
      border-radius: 8px;
    }

    ul {
      margin: 0;
      padding-left: 1.2rem;
      color: var(--muted);
    }

    li { margin-bottom: 0.35rem; }
    li:last-child { margin-bottom: 0; }

    code {
      font-family: var(--mono);
      font-size: 0.9em;
      color: var(--accent);
      background: var(--accent-soft);
      padding: 1px 6px;
      border-radius: 5px;
    }

    footer {
      margin-top: 1.75rem;
      font-size: 13px;
      color: var(--muted);
      text-align: center;
    }
  </style>
</head>
<body>
  <div class="wrap">
    <header>
      <span class="tag">Proyecto Académico · Universidad de Panamá</span>
      <h1>Calculadora de Métodos Numéricos</h1>
      <p class="subtitle">
        Interfaz web en Reflex para aproximar raíces de funciones mediante Bisección y Secante.
      </p>
    </header>

    <section>
      <h2>¿De qué trata?</h2>
      <p>
        Aplicación web interactiva donde el usuario ingresa una función, parámetros iniciales, tolerancia
        y límite de iteraciones para obtener la raíz aproximada, el error final, un mensaje resumen
        y la tabla paso a paso.
      </p>
    </section>

    <section>
      <h2>¿Qué se usó?</h2>
      <div class="pills">
        <span class="pill">Python</span>
        <span class="pill">Reflex</span>
        <span class="pill">httpx</span>
        <span class="pill">API REST (127.0.0.1:8000)</span>
        <span class="pill">CSS / Canvas</span>
      </div>
    </section>

    <section>
      <h2>Información importante</h2>
      <ul>
        <li><strong>Métodos incluidos:</strong> Bisección (<code>POST /biseccion</code>) y Secante (<code>POST /secante</code>).</li>
        <li><strong>Estado en vivo:</strong> verifica la conexión del backend en <code>GET /</code> y permite copiar el resultado.</li>
        <li><strong>Requisito:</strong> tener el servidor API encendido en <code>http://127.0.0.1:8000</code> antes de ejecutar <code>reflex run</code>.</li>
      </ul>
    </section>

    <footer>Ing. Informática · Documentación para GitHub</footer>
  </div>
</body>
</html>
