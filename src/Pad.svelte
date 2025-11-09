<script>
    import { onMount, onDestroy } from "svelte";

    export let padNumber;
    export let assignedStem = null;
    export let availableStems = [];

    let actx;
    let audioBuffer;
    let isPlaying = false;
    let isLoading = false;
    let showStemSelector = false;
    let currentSourceNode = null;

    // Load and decode audio when a stem is assigned
    async function loadStem(stemPath) {
        if (!stemPath) return;

        isLoading = true;
        try {
            if (!actx) {
                actx = new (AudioContext || webkitAudioContext)();
            }

            const response = await fetch(stemPath, { mode: "cors" });
            const arrayBuffer = await response.arrayBuffer();
            audioBuffer = await actx.decodeAudioData(arrayBuffer);
            console.log(`Loaded stem for pad ${padNumber}:`, stemPath);
        } catch (error) {
            console.error(`Error loading stem for pad ${padNumber}:`, error);
        } finally {
            isLoading = false;
        }
    }

    // Play the assigned stem (one-shot mode)
    function triggerPad() {
        if (!audioBuffer || isLoading) return;

        // Stop any currently playing sound on this pad
        if (currentSourceNode) {
            try {
                currentSourceNode.stop();
            } catch (e) {
                // Already stopped
            }
        }

        // Create new source node for playback
        currentSourceNode = actx.createBufferSource();
        currentSourceNode.buffer = audioBuffer;
        currentSourceNode.connect(actx.destination);

        // Visual feedback
        isPlaying = true;
        currentSourceNode.onended = () => {
            isPlaying = false;
            currentSourceNode = null;
        };

        currentSourceNode.start(0);
    }

    // Handle stem selection
    function selectStem(stem) {
        assignedStem = stem;
        showStemSelector = false;
        loadStem(stem);
    }

    function toggleStemSelector() {
        showStemSelector = !showStemSelector;
    }

    // Load stem when assigned
    $: if (assignedStem) {
        loadStem(assignedStem);
    }

    onDestroy(() => {
        if (currentSourceNode) {
            try {
                currentSourceNode.stop();
            } catch (e) {
                // Already stopped
            }
        }
    });

    // Extract stem name from path
    function getStemName(path) {
        if (!path) return '';
        return path.split('/').pop().replace('.wav', '');
    }
</script>

<div class="pad-container">
    <button
        class="pad"
        class:active={isPlaying}
        class:assigned={assignedStem}
        class:loading={isLoading}
        on:click={triggerPad}
        disabled={!assignedStem || isLoading}
    >
        <div class="pad-number">{padNumber}</div>
        {#if isLoading}
            <div class="pad-label">Loading...</div>
        {:else if assignedStem}
            <div class="pad-label">{getStemName(assignedStem)}</div>
        {:else}
            <div class="pad-label">Empty</div>
        {/if}
    </button>

    <button class="assign-btn" on:click={toggleStemSelector}>
        {assignedStem ? '↻' : '+'}
    </button>

    {#if showStemSelector}
        <div class="stem-selector">
            <div class="stem-selector-header">
                <span>Select Stem</span>
                <button on:click={() => showStemSelector = false}>✕</button>
            </div>
            <div class="stem-list">
                {#each availableStems as stem}
                    <button
                        class="stem-option"
                        class:selected={stem === assignedStem}
                        on:click={() => selectStem(stem)}
                    >
                        {getStemName(stem)}
                    </button>
                {/each}
                {#if availableStems.length === 0}
                    <div class="no-stems">No stems available</div>
                {/if}
            </div>
        </div>
    {/if}
</div>

<style>
    .pad-container {
        position: relative;
        display: flex;
        flex-direction: column;
        gap: 4px;
    }

    .pad {
        width: 100%;
        aspect-ratio: 1;
        border: none;
        border-radius: 8px;
        background: linear-gradient(145deg, #2a2a2a, #1a1a1a);
        box-shadow:
            5px 5px 10px rgba(0, 0, 0, 0.5),
            -2px -2px 8px rgba(60, 60, 60, 0.1);
        cursor: pointer;
        transition: all 0.1s ease;
        display: flex;
        flex-direction: column;
        align-items: center;
        justify-content: center;
        padding: 8px;
        position: relative;
        color: #666;
        font-family: 'Courier New', monospace;
    }

    .pad:not(:disabled):hover {
        transform: translateY(-2px);
        box-shadow:
            6px 6px 12px rgba(0, 0, 0, 0.6),
            -3px -3px 10px rgba(60, 60, 60, 0.15);
    }

    .pad:not(:disabled):active,
    .pad.active {
        transform: translateY(1px);
        box-shadow:
            2px 2px 5px rgba(0, 0, 0, 0.5) inset,
            -1px -1px 3px rgba(60, 60, 60, 0.1) inset;
        background: linear-gradient(145deg, #ff6b35, #f94f18);
        color: white;
    }

    .pad.assigned {
        background: linear-gradient(145deg, #3a3a3a, #2a2a2a);
        color: #00ff88;
    }

    .pad.assigned:not(:disabled):hover {
        background: linear-gradient(145deg, #4a4a4a, #3a3a3a);
    }

    .pad:disabled {
        cursor: not-allowed;
        opacity: 0.5;
    }

    .pad.loading {
        background: linear-gradient(145deg, #3a3a2a, #2a2a1a);
        color: #ffaa00;
    }

    .pad-number {
        font-size: 0.7em;
        font-weight: bold;
        opacity: 0.5;
        margin-bottom: 4px;
    }

    .pad-label {
        font-size: 0.65em;
        text-align: center;
        word-wrap: break-word;
        max-width: 100%;
        overflow: hidden;
        text-overflow: ellipsis;
    }

    .assign-btn {
        width: 100%;
        padding: 4px;
        border: 1px solid #333;
        border-radius: 4px;
        background: #1a1a1a;
        color: #00ff88;
        cursor: pointer;
        font-size: 0.9em;
        transition: all 0.2s ease;
    }

    .assign-btn:hover {
        background: #2a2a2a;
        border-color: #00ff88;
    }

    .stem-selector {
        position: absolute;
        top: 0;
        left: 100%;
        margin-left: 8px;
        background: #1a1a1a;
        border: 2px solid #00ff88;
        border-radius: 8px;
        min-width: 200px;
        max-width: 300px;
        z-index: 1000;
        box-shadow: 0 4px 12px rgba(0, 0, 0, 0.5);
    }

    .stem-selector-header {
        display: flex;
        justify-content: space-between;
        align-items: center;
        padding: 8px 12px;
        background: #2a2a2a;
        border-bottom: 1px solid #00ff88;
        color: #00ff88;
        font-weight: bold;
        border-radius: 6px 6px 0 0;
    }

    .stem-selector-header button {
        background: none;
        border: none;
        color: #ff4444;
        cursor: pointer;
        font-size: 1.2em;
        padding: 0;
        width: 24px;
        height: 24px;
    }

    .stem-selector-header button:hover {
        color: #ff6666;
    }

    .stem-list {
        max-height: 300px;
        overflow-y: auto;
        padding: 4px;
    }

    .stem-option {
        display: block;
        width: 100%;
        padding: 8px 12px;
        margin: 2px 0;
        background: #2a2a2a;
        border: 1px solid #333;
        border-radius: 4px;
        color: #ccc;
        cursor: pointer;
        text-align: left;
        transition: all 0.2s ease;
        font-size: 0.9em;
    }

    .stem-option:hover {
        background: #3a3a3a;
        border-color: #00ff88;
        color: #00ff88;
    }

    .stem-option.selected {
        background: #00ff8822;
        border-color: #00ff88;
        color: #00ff88;
    }

    .no-stems {
        padding: 20px;
        text-align: center;
        color: #666;
        font-style: italic;
    }
</style>
