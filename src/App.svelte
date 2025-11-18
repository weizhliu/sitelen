<script lang="ts">
  let inputText = '';
</script>

<main>
  <h1>sitelen pona converter</h1>

  <div class="converter">
    <div class="input-section">
      <label for="text-input">Type in Toki Pona:</label>
      <input
        id="text-input"
        type="text"
        bind:value={inputText}
        placeholder="toki"
      />
    </div>

    {#if inputText}
      <div class="output-section">
        <div class="sitelen-pona">
          {inputText}
        </div>
      </div>
    {/if}
  </div>
</main>

<style>
  main {
    max-width: 800px;
    margin: 0 auto;
    padding: 2rem;
  }

  h1 {
    text-align: center;
    margin-bottom: 2rem;
  }

  .converter {
    display: flex;
    flex-direction: column;
    gap: 2rem;
  }

  .input-section {
    display: flex;
    flex-direction: column;
    gap: 0.5rem;
  }

  label {
    font-size: 1.1rem;
    font-weight: 500;
  }

  input {
    padding: 1rem;
    font-size: 1.2rem;
    border: 2px solid #646cff;
    border-radius: 8px;
    background-color: transparent;
    color: inherit;
  }

  input:focus {
    outline: none;
    border-color: #535bf2;
    box-shadow: 0 0 0 3px rgba(100, 108, 255, 0.1);
  }

  .output-section {
    padding: 2rem;
    border: 2px solid #646cff;
    border-radius: 8px;
    background-color: rgba(100, 108, 255, 0.05);
  }

  .sitelen-pona {
    font-family: 'sitelen pona', sans-serif;
    font-size: 4rem;
    line-height: 1.5;
    text-align: center;
    word-wrap: break-word;
  }
</style>
