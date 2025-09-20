<script>
  import { onDestroy } from 'svelte';

  let count = 0;
  let record = 0;
  const name = "Yehoks Counter";
  let multiplicador = 1;

  const infinitos = [
    { label: "+2 Clicks Extra", precio: 420, bonus: 2, id: "i2" },
    { label: "+4 Clicks Extra", precio: 890, bonus: 4, id: "i4" }
  ];

  let mejorasUnicas = [
    { id: "m5", label: "+5 Clicks Extra", precio: 1350, bonus: 5 },
    { id: "m10", label: "+10 Clicks Extra", precio: 2000, bonus: 10 },
    { id: "m15", label: "+15 Clicks Extra", precio: 2800, bonus: 15 },
    { id: "m20", label: "+20 Clicks Extra", precio: 3200, bonus: 20 },
    { id: "m30", label: "+30 Clicks Extra", precio: 4500, bonus: 30 },
    { id: "m40", label: "+40 Clicks Extra", precio: 6000, bonus: 40 },
    { id: "m50", label: "+50 Clicks Extra", precio: 8200, bonus: 50 }
  ];

  let tiendaDesbloqueada = false;

  let compra33 = false; 
  let intervalo33;
  let urlFondo = 'https://upload.wikimedia.org/wikipedia/commons/5/5f/Fernando_Alonso_2021.jpg';

  function agregar() {
    count += multiplicador;
    if (count > record) record = count;
    if (!tiendaDesbloqueada && count >= 100) tiendaDesbloqueada = true;
  }

  function reiniciar() {
    count = 0;
  }
  function comprarInfinito(m) {
    if (count >= m.precio) {
      count -= m.precio;
      multiplicador += m.bonus;
    } else alert("No tienes suficientes clicks.");
  }

  function comprarUnica(m) {
    if (count >= m.precio) {
      count -= m.precio;
      multiplicador += m.bonus;
      mejorasUnicas = mejorasUnicas.filter(x => x.id !== m.id);
    } else alert("No tienes suficientes clicks.");
  }
  function comprar33() {
    if (count >= 33333) {
      count -= 33333;
      multiplicador += 33;
      compra33 = true;
			
      intervalo33 = setInterval(() => {
        count += 33;
        if (count > record) record = count;
      }, 33000);
    } else alert("No tienes suficientes clicks.");
  }
  onDestroy(() => {
    clearInterval(intervalo33);
  });
</script>

<style>
  :global(body) {
    font-family: system-ui, -apple-system, "Segoe UI", Roboto, "Helvetica Neue", Arial;
    margin: 0;
    padding: 0;
    display: flex;
    height: 100vh;
    background: #f6f7fb;
  }
  .container { display: flex; width: 100%; height: 100%; }
  .store {
    width: 250px;
    background: #1f2937;
    color: white;
    padding: 1rem;
    overflow-y: auto;
  }
  .store h2 { font-size: 1.2rem; color: #22c55e; margin-bottom: 0.8rem; }
  .item { display: flex; justify-content: space-between; align-items: center; padding: 0.5rem; background: #374151; border-radius: 6px; margin-bottom: 0.5rem; }
  .buy { background: #16a34a; color: white; padding: 0.3rem 0.6rem; border-radius: 6px; font-size: 0.85rem; }
  .main { flex: 1; display: flex; justify-content: center; align-items: center; }
  .card { background: #525252; padding: 2rem; border-radius: 12px; box-shadow: 0 8px 20px rgba(0,0,0,0.06); width: 350px; text-align: center; color: white; position: relative; }

  .fondo33 {
    position: absolute;
    top: 0; left: 0; right: 0; bottom: 0;
    background: url({urlFondo}) center/cover no-repeat;
    opacity: 0.2;
    border-radius: 12px;
    z-index: 0;
  }

  .content { position: relative; z-index: 1; }
  .count { font-size: 2.4rem; font-weight: 700; margin: 0.6rem 0 0.2rem 0; }
  .record { font-size: 1rem; font-weight: 500; margin-bottom: 0.5rem; color: #facc15; }
  .mult { font-size: 0.9rem; margin-bottom: 1rem; color: #a5f3fc; }
  .controls { display: flex; gap: 0.6rem; justify-content: center; margin-bottom: 1rem; }
  button:active { transform: translateY(1px); }
  .add { background: #4f46e5; color: white; }
  .reset { background: #e5e7eb; color: #111827; }
</style>

<div class="container">
  {#if tiendaDesbloqueada}
    <div class="store">
      <h2>= Tienda</h2>


      {#each infinitos as m}
        <div class="item">
          <span>{m.label} ({m.precio})</span>
          <button class="buy" on:click={() => comprarInfinito(m)}>Comprar</button>
        </div>
      {/each}

      {#each mejorasUnicas as m (m.id)}
        <div class="item">
          <span>{m.label} ({m.precio})</span>
          <button class="buy" on:click={() => comprarUnica(m)}>Comprar</button>
        </div>
      {/each}

      {#if count >= 33333 && !compra33}
        <div class="item">
          <span>+33 Clicks / 33 seg (33,333)</span>
          <button class="buy" on:click={comprar33}>Comprar</button>
        </div>
      {/if}
    </div>
  {/if}

  <div class="main">
    <div class="card">
      {#if compra33}
        <div class="fondo33"></div>
      {/if}
      <div class="content">
        <h1>{name}</h1>
        <div class="count">{count}</div>
        <div class="record">< Récord: {record}</div>
        <div class="mult">¡ Multiplicador actual: x{multiplicador}</div>

        <div class="controls">
          <button class="add" on:click={agregar}>Agregar</button>
          <button class="reset" on:click={reiniciar}>Reiniciar</button>
        </div>
      </div>
    </div>
  </div>
</div>
