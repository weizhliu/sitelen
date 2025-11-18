<script lang="ts">
  import { onMount } from 'svelte';
  import Anthropic from '@anthropic-ai/sdk';

  let apiKey = '';
  let showApiKey = false;
  let showApiKeySection = true;
  let translateText = '';
  let tokiPonaText = '';
  let isTranslating = false;
  let isAnalyzing = false;
  let analysis = '';
  let error = '';

  // Load API key from localStorage on mount
  onMount(() => {
    const savedKey = localStorage.getItem('claude-api-key');
    if (savedKey) {
      apiKey = savedKey;
      showApiKeySection = false; // Hide section if key exists
    }
  });

  // Save API key to localStorage
  function saveApiKey() {
    if (apiKey.trim()) {
      localStorage.setItem('claude-api-key', apiKey.trim());
      error = '';
      showApiKeySection = false; // Hide section after saving
    }
  }

  // Clear API key
  function clearApiKey() {
    apiKey = '';
    localStorage.removeItem('claude-api-key');
    showApiKeySection = true; // Show section when clearing
  }

  // Translate text to Toki Pona using Claude API with streaming
  async function translateToTokiPona() {
    if (!apiKey.trim()) {
      error = 'Please enter your Claude API key first';
      return;
    }

    if (!translateText.trim()) {
      error = 'Please enter text to translate';
      return;
    }

    isTranslating = true;
    error = '';
    tokiPonaText = '';
    analysis = ''; // Clear previous analysis

    try {
      const anthropic = new Anthropic({
        apiKey: apiKey.trim(),
        dangerouslyAllowBrowser: true
      });

      const stream = await anthropic.messages.stream({
        model: 'claude-sonnet-4-5-20250929',
        max_tokens: 1024,
        messages: [{
          role: 'user',
          content: `Translate the following text to Toki Pona. Only output the Toki Pona translation, nothing else. No explanations, no original text, just the Toki Pona translation:\n\n${translateText}`
        }]
      });

      for await (const chunk of stream) {
        if (chunk.type === 'content_block_delta' &&
            chunk.delta.type === 'text_delta') {
          tokiPonaText += chunk.delta.text;
        }
      }

      // Auto-analyze after translation completes
      if (tokiPonaText.trim()) {
        await analyzeSentence();
      }

    } catch (err) {
      error = err instanceof Error ? err.message : 'Translation failed';
      console.error('Translation error:', err);
    } finally {
      isTranslating = false;
    }
  }

  // Analyze the Toki Pona sentence
  async function analyzeSentence() {
    if (!apiKey.trim() || !tokiPonaText.trim()) {
      return;
    }

    isAnalyzing = true;
    analysis = '';

    try {
      const anthropic = new Anthropic({
        apiKey: apiKey.trim(),
        dangerouslyAllowBrowser: true
      });

      const stream = await anthropic.messages.stream({
        model: 'claude-sonnet-4-5-20250929',
        max_tokens: 2048,
        messages: [{
          role: 'user',
          content: `Analyze this Toki Pona sentence word by word.

IMPORTANT: Provide your analysis in the SAME LANGUAGE as the original text: "${translateText}"

Toki Pona sentence: ${tokiPonaText}

Format your response EXACTLY like this:

WORD: [word]
MEANING: [brief core meaning]
FUNCTION: [brief role in sentence]

WORD: [next word]
MEANING: [brief core meaning]
FUNCTION: [brief role in sentence]

(repeat for each word)

OVERALL:
[One concise sentence explaining how the words combine to create the meaning]`
        }]
      });

      for await (const chunk of stream) {
        if (chunk.type === 'content_block_delta' &&
            chunk.delta.type === 'text_delta') {
          analysis += chunk.delta.text;
        }
      }

    } catch (err) {
      error = err instanceof Error ? err.message : 'Analysis failed';
      console.error('Analysis error:', err);
    } finally {
      isAnalyzing = false;
    }
  }

  // Parse analysis into structured format
  function parseAnalysis(text: string) {
    const lines = text.split('\n');
    const words: Array<{word: string, meaning: string, function: string}> = [];
    let overall = '';
    let currentWord: any = {};
    let inOverall = false;

    for (const line of lines) {
      const trimmed = line.trim();

      if (trimmed.startsWith('OVERALL:')) {
        inOverall = true;
        continue;
      }

      if (inOverall) {
        overall += line + '\n';
        continue;
      }

      if (trimmed.startsWith('WORD:')) {
        if (currentWord.word) {
          words.push(currentWord);
        }
        currentWord = { word: trimmed.replace('WORD:', '').trim(), meaning: '', function: '' };
      } else if (trimmed.startsWith('MEANING:')) {
        currentWord.meaning = trimmed.replace('MEANING:', '').trim();
      } else if (trimmed.startsWith('FUNCTION:')) {
        currentWord.function = trimmed.replace('FUNCTION:', '').trim();
      }
    }

    if (currentWord.word) {
      words.push(currentWord);
    }

    return { words, overall: overall.trim() };
  }

  // Handle Enter key in translation input
  function handleKeydown(event: KeyboardEvent) {
    if (event.key === 'Enter' && !isTranslating) {
      translateToTokiPona();
    }
  }
</script>

<!-- API Key Status in Corner -->
{#if !showApiKeySection}
  <div class="api-status-corner">
    <button
      type="button"
      class="corner-key-btn"
      on:click={() => showApiKeySection = true}
      title="Change API Key"
    >
      🔑 API Key Set
    </button>
  </div>
{/if}

<main>
  <h1>sitelen pona converter</h1>

  <div class="converter">
    <!-- API Key Section -->
    {#if showApiKeySection}
      <div class="api-section">
        <label for="api-key">Claude API Key:</label>
        <div class="api-input-group">
          <input
            id="api-key"
            type={showApiKey ? 'text' : 'password'}
            bind:value={apiKey}
            on:blur={saveApiKey}
            placeholder="sk-ant-..."
            class="api-key-input"
          />
          <button
            type="button"
            class="toggle-btn"
            on:click={() => showApiKey = !showApiKey}
          >
            {showApiKey ? '🙈' : '👁️'}
          </button>
          {#if apiKey}
            <button
              type="button"
              class="clear-btn"
              on:click={clearApiKey}
            >
              Clear
            </button>
          {/if}
        </div>
      </div>
    {/if}

    <!-- Translation Section -->
    <div class="input-section">
      <label for="translate-input">Translate to Toki Pona:</label>
      <div class="translate-group">
        <input
          id="translate-input"
          type="text"
          bind:value={translateText}
          on:keydown={handleKeydown}
          placeholder="Enter text in any language..."
          disabled={isTranslating}
        />
        <button
          type="button"
          class="translate-btn"
          on:click={translateToTokiPona}
          disabled={isTranslating || !apiKey.trim()}
        >
          {isTranslating ? 'Translating...' : 'Translate'}
        </button>
      </div>
    </div>

    <!-- Error Display -->
    {#if error}
      <div class="error-section">
        {error}
      </div>
    {/if}

    <!-- Toki Pona Output and Sitelen Pona Display -->
    {#if tokiPonaText}
      <div class="output-section">
        <div class="toki-pona-text">
          <strong>Toki Pona:</strong> {tokiPonaText}
        </div>
        <div class="sitelen-pona">
          {tokiPonaText}
        </div>
      </div>

      <!-- Analysis Section -->
      <div class="analysis-section">
        <div class="analysis-header">
          <h3>Word-by-Word Analysis</h3>
          {#if isAnalyzing}
            <span class="analyzing-badge">Analyzing...</span>
          {/if}
        </div>
        {#if analysis}
          {@const parsed = parseAnalysis(analysis)}

          <!-- Word-by-Word Grid -->
          <div class="word-grid">
            {#each parsed.words as item}
              <div class="word-row">
                <div class="word-glyph">
                  <div class="sitelen-word">{item.word}</div>
                </div>
                <div class="word-info">
                  <div class="word-meaning">
                    <strong>Meaning:</strong> {item.meaning}
                  </div>
                  <div class="word-function">
                    <strong>Function:</strong> {item.function}
                  </div>
                </div>
              </div>
            {/each}
          </div>

          <!-- Overall Explanation -->
          {#if parsed.overall}
            <div class="overall-explanation">
              <h4>Overall Explanation</h4>
              <p>{parsed.overall}</p>
            </div>
          {/if}
        {:else if !isAnalyzing}
          <button
            type="button"
            class="analyze-btn"
            on:click={analyzeSentence}
          >
            Analyze Sentence
          </button>
        {/if}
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
    gap: 1.5rem;
  }

  .api-section {
    display: flex;
    flex-direction: column;
    gap: 0.5rem;
    padding: 1rem;
    background-color: rgba(100, 108, 255, 0.03);
    border-radius: 8px;
    border: 1px dashed #646cff;
  }

  .api-status-corner {
    position: fixed;
    top: 1rem;
    right: 1rem;
    z-index: 1000;
  }

  .corner-key-btn {
    padding: 0.5rem 1rem;
    font-size: 0.85rem;
    background-color: rgba(100, 255, 100, 0.1);
    color: #4caf50;
    border: 1px solid rgba(100, 200, 100, 0.5);
    border-radius: 20px;
    box-shadow: 0 2px 8px rgba(0, 0, 0, 0.1);
    transition: all 0.2s;
  }

  .corner-key-btn:hover:not(:disabled) {
    background-color: rgba(100, 200, 100, 0.2);
    border-color: #4caf50;
    box-shadow: 0 4px 12px rgba(0, 0, 0, 0.15);
    transform: translateY(-1px);
  }

  .api-input-group {
    display: flex;
    gap: 0.5rem;
  }

  .api-key-input {
    flex: 1;
    padding: 0.75rem;
    font-size: 1rem;
    border: 2px solid #646cff;
    border-radius: 8px;
    background-color: transparent;
    color: inherit;
  }

  .input-section {
    display: flex;
    flex-direction: column;
    gap: 0.5rem;
  }

  .translate-group {
    display: flex;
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

  input:disabled {
    opacity: 0.5;
    cursor: not-allowed;
  }

  .translate-group input {
    flex: 1;
  }

  button {
    padding: 0.75rem 1.5rem;
    font-size: 1rem;
    font-weight: 500;
    border: 2px solid #646cff;
    border-radius: 8px;
    background-color: #646cff;
    color: white;
    cursor: pointer;
    transition: all 0.2s;
  }

  button:hover:not(:disabled) {
    background-color: #535bf2;
    border-color: #535bf2;
  }

  button:disabled {
    opacity: 0.5;
    cursor: not-allowed;
  }

  .toggle-btn,
  .clear-btn {
    padding: 0.75rem 1rem;
    font-size: 0.9rem;
  }

  .toggle-btn {
    background-color: transparent;
    color: #646cff;
    border: 2px solid #646cff;
  }

  .toggle-btn:hover:not(:disabled) {
    background-color: rgba(100, 108, 255, 0.1);
  }

  .clear-btn {
    background-color: #ff6464;
    border-color: #ff6464;
  }

  .clear-btn:hover:not(:disabled) {
    background-color: #ff4444;
    border-color: #ff4444;
  }

  .error-section {
    padding: 1rem;
    background-color: rgba(255, 100, 100, 0.1);
    border: 2px solid #ff6464;
    border-radius: 8px;
    color: #ff6464;
    font-weight: 500;
  }

  .output-section {
    padding: 2rem;
    border: 2px solid #646cff;
    border-radius: 8px;
    background-color: rgba(100, 108, 255, 0.05);
    display: flex;
    flex-direction: column;
    gap: 1.5rem;
  }

  .toki-pona-text {
    font-size: 1.1rem;
    line-height: 1.6;
    padding: 1rem;
    background-color: rgba(255, 255, 255, 0.05);
    border-radius: 4px;
  }

  .sitelen-pona {
    font-family: 'sitelen pona', sans-serif;
    font-size: 4rem;
    line-height: 1.5;
    text-align: center;
    word-wrap: break-word;
  }

  .analysis-section {
    padding: 1.5rem;
    border: 2px solid #646cff;
    border-radius: 8px;
    background-color: rgba(100, 108, 255, 0.03);
  }

  .analysis-header {
    display: flex;
    justify-content: space-between;
    align-items: center;
    margin-bottom: 1rem;
  }

  .analysis-header h3 {
    margin: 0;
    font-size: 1.3rem;
    color: #646cff;
  }

  .analyzing-badge {
    padding: 0.25rem 0.75rem;
    background-color: rgba(100, 108, 255, 0.2);
    color: #646cff;
    border-radius: 12px;
    font-size: 0.85rem;
    font-weight: 500;
  }

  .word-grid {
    display: flex;
    flex-direction: column;
    gap: 1rem;
  }

  .word-row {
    display: grid;
    grid-template-columns: 150px 1fr;
    gap: 1.5rem;
    padding: 1rem;
    background-color: rgba(255, 255, 255, 0.02);
    border-radius: 8px;
    border-left: 4px solid #646cff;
  }

  .word-glyph {
    display: flex;
    align-items: center;
    justify-content: center;
    padding: 0.5rem;
    background-color: rgba(100, 108, 255, 0.05);
    border-radius: 4px;
  }

  .sitelen-word {
    font-family: 'sitelen pona', sans-serif;
    font-size: 3rem;
    line-height: 1;
    text-align: center;
  }

  .word-info {
    display: flex;
    flex-direction: column;
    gap: 0.5rem;
    justify-content: center;
  }

  .word-meaning {
    font-size: 1rem;
    line-height: 1.5;
  }

  .word-function {
    font-size: 0.95rem;
    line-height: 1.5;
    color: rgba(255, 255, 255, 0.8);
  }

  .overall-explanation {
    margin-top: 1.5rem;
    padding: 1.5rem;
    background-color: rgba(100, 108, 255, 0.08);
    border-radius: 8px;
    border: 2px dashed #646cff;
  }

  .overall-explanation h4 {
    margin: 0 0 1rem 0;
    color: #646cff;
    font-size: 1.2rem;
  }

  .overall-explanation p {
    margin: 0;
    line-height: 1.8;
    white-space: pre-wrap;
  }

  .analyze-btn {
    width: 100%;
    padding: 1rem;
    background-color: transparent;
    color: #646cff;
    border: 2px dashed #646cff;
  }

  .analyze-btn:hover:not(:disabled) {
    background-color: rgba(100, 108, 255, 0.1);
    border-style: solid;
  }

  @media (max-width: 600px) {
    .word-row {
      grid-template-columns: 1fr;
      gap: 1rem;
    }

    .sitelen-word {
      font-size: 2.5rem;
    }
  }
</style>
