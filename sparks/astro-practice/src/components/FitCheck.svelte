<script>
  // "Would it fit?": looks up one Pokémon on PokéAPI, in the browser, and compares its
  // types with the party's. The party arrives as a prop: plain data the page fetched at
  // build time, so this island never fetches the party again.
  let { party } = $props(); // [{ name: 'pikachu', types: ['electric'] }, ...]

  let name = $state('');
  let loading = $state(false);
  let error = $state(null); // what's wrong, shown under the field and read out
  let found = $state(null); // { name, sprite, types } once a lookup succeeds
  let nameInput;

  // Party members that share at least one type with the Pokémon we found.
  const overlaps = $derived(
    found === null
      ? []
      : party
          .map((member) => ({
            name: member.name,
            shared: member.types.filter((type) => found.types.includes(type)),
          }))
          .filter((member) => member.shared.length > 0),
  );

  // Its types that nobody in the party has yet.
  const newTypes = $derived(
    found === null ? [] : found.types.filter((type) => !party.some((m) => m.types.includes(type))),
  );

  async function handleSubmit(event) {
    event.preventDefault();
    if (loading) {
      return; // one lookup at a time
    }
    const query = name.trim().toLowerCase();
    error = null;
    found = null;
    if (query === '') {
      error = 'Type a Pokémon name first, like gyarados.';
      nameInput.focus();
      return;
    }

    loading = true;
    try {
      const response = await fetch(`https://pokeapi.co/api/v2/pokemon/${encodeURIComponent(query)}`);
      if (!response.ok) {
        throw new Error(
          response.status === 404
            ? `No Pokémon is called “${query}”. Check the spelling.`
            : `PokéAPI couldn't answer (error ${response.status}). Try again in a moment.`,
        );
      }
      const data = await response.json();
      found = {
        name: data.name,
        sprite: data.sprites.front_default,
        types: data.types.map((t) => t.type.name),
      };
    } catch (err) {
      // A TypeError means the request never got an answer (offline, blocked).
      error = err instanceof TypeError ? 'Couldn’t reach PokéAPI. Check your connection and try again.' : err.message;
      nameInput.focus();
    } finally {
      loading = false;
    }
  }
</script>

<form class="fit" onsubmit={handleSubmit} novalidate aria-busy={loading}>
  <label for="fit-name">Pokémon name</label>
  <div class="row">
    <input
      id="fit-name"
      type="text"
      autocomplete="off"
      spellcheck="false"
      bind:value={name}
      bind:this={nameInput}
      aria-invalid={error !== null}
      aria-describedby={error !== null ? 'fit-error' : undefined}
    />
    <button type="submit">{loading ? 'Looking up…' : 'Would it fit?'}</button>
  </div>
  <p id="fit-error" class="error" aria-live="assertive">{error ?? ''}</p>
</form>

<div class="result" role="status">
  {#if loading}
    <p>Looking up {name.trim().toLowerCase()}…</p>
  {:else if found}
    <div class="found">
      {#if found.sprite}
        <img src={found.sprite} alt="" width="96" height="96" />
      {/if}
      <div>
        <h3>{found.name}</h3>
        <p>{found.types.join(' / ')}</p>
      </div>
    </div>
    {#if newTypes.length > 0}
      <p>
        <strong>It adds something new:</strong>
        {newTypes.join(' and ')}, which nobody in the party has.
      </p>
    {:else}
      <p><strong>Nothing new:</strong> the party already covers every type it has.</p>
    {/if}
    {#if overlaps.length > 0}
      <p>Already covered by:</p>
      <ul>
        {#each overlaps as member}
          <li><span class="cap">{member.name}</span> ({member.shared.join(', ')})</li>
        {/each}
      </ul>
    {/if}
  {/if}
</div>

<style>
  .fit {
    display: grid;
    gap: 0.35rem;
  }
  label {
    font-weight: 600;
  }
  .row {
    display: flex;
    flex-wrap: wrap;
    gap: 0.5rem;
  }
  input {
    flex: 1 1 12rem;
    max-width: 20rem;
    font: inherit;
    padding: 0.35rem 0.5rem;
  }
  button {
    font: inherit;
    padding: 0.35rem 0.9rem;
  }
  p {
    margin: 0.25rem 0;
  }
  .error {
    color: light-dark(#a1001b, #ff9aa6);
    font-weight: 600;
  }
  .found {
    display: flex;
    align-items: center;
    gap: 0.75rem;
  }
  h3,
  .cap {
    margin: 0;
    text-transform: capitalize;
  }
  img {
    image-rendering: pixelated;
  }
</style>
