<script>
    import Pad from './Pad.svelte';
    import { onMount } from 'svelte';

    export let availableStems = [];

    // Initialize 16 pads with their assignments (stored in localStorage if available)
    let padAssignments = [];

    // Initialize pad assignments
    function initializePads() {
        // Try to load from localStorage
        const saved = localStorage.getItem('mpc-pad-assignments');
        if (saved) {
            try {
                padAssignments = JSON.parse(saved);
            } catch (e) {
                console.error('Failed to load pad assignments:', e);
                padAssignments = Array(16).fill(null);
            }
        } else {
            padAssignments = Array(16).fill(null);
        }
    }

    // Save pad assignments to localStorage
    function savePadAssignments() {
        localStorage.setItem('mpc-pad-assignments', JSON.stringify(padAssignments));
    }

    // Update pad assignment
    function updatePadAssignment(padIndex, stem) {
        padAssignments[padIndex] = stem;
        savePadAssignments();
    }

    // Clear all pads
    function clearAllPads() {
        if (confirm('Clear all pad assignments?')) {
            padAssignments = Array(16).fill(null);
            savePadAssignments();
        }
    }

    // Quick assign stems to first 8 pads
    function quickAssign() {
        for (let i = 0; i < Math.min(8, availableStems.length); i++) {
            padAssignments[i] = availableStems[i];
        }
        savePadAssignments();
    }

    onMount(() => {
        initializePads();
    });
</script>

<div class="mpc-container">
    <div class="mpc-header">
        <h2>MPC Pads</h2>
        <div class="mpc-controls">
            <button class="control-btn" on:click={quickAssign} disabled={availableStems.length === 0}>
                Quick Assign
            </button>
            <button class="control-btn danger" on:click={clearAllPads}>
                Clear All
            </button>
        </div>
    </div>

    <div class="pad-grid">
        {#each Array(16) as _, i}
            <Pad
                padNumber={i + 1}
                availableStems={availableStems}
                bind:assignedStem={padAssignments[i]}
                on:assign={() => savePadAssignments()}
            />
        {/each}
    </div>

    <div class="mpc-info">
        <p>Click a pad to trigger its sound. Use the +/↻ buttons to assign stems to pads.</p>
        <p>Assigned pads: {padAssignments.filter(p => p).length} / 16</p>
    </div>
</div>

<style>
    .mpc-container {
        width: 100%;
        max-width: 800px;
        margin: 0 auto;
        padding: 20px;
        background: linear-gradient(145deg, #1a1a1a, #0a0a0a);
        border-radius: 16px;
        box-shadow:
            0 8px 32px rgba(0, 0, 0, 0.5),
            inset 0 1px 2px rgba(255, 255, 255, 0.05);
    }

    .mpc-header {
        display: flex;
        justify-content: space-between;
        align-items: center;
        margin-bottom: 20px;
        padding-bottom: 16px;
        border-bottom: 2px solid #333;
    }

    .mpc-header h2 {
        margin: 0;
        color: #00ff88;
        font-family: 'Courier New', monospace;
        font-size: 1.8em;
        text-transform: uppercase;
        letter-spacing: 2px;
        text-shadow: 0 0 10px rgba(0, 255, 136, 0.5);
    }

    .mpc-controls {
        display: flex;
        gap: 8px;
    }

    .control-btn {
        padding: 8px 16px;
        background: #2a2a2a;
        border: 1px solid #00ff88;
        border-radius: 6px;
        color: #00ff88;
        cursor: pointer;
        font-family: 'Courier New', monospace;
        font-size: 0.9em;
        transition: all 0.2s ease;
    }

    .control-btn:hover:not(:disabled) {
        background: #00ff8822;
        transform: translateY(-1px);
        box-shadow: 0 2px 8px rgba(0, 255, 136, 0.3);
    }

    .control-btn:active {
        transform: translateY(0);
    }

    .control-btn:disabled {
        opacity: 0.3;
        cursor: not-allowed;
    }

    .control-btn.danger {
        border-color: #ff4444;
        color: #ff4444;
    }

    .control-btn.danger:hover {
        background: #ff444422;
        box-shadow: 0 2px 8px rgba(255, 68, 68, 0.3);
    }

    .pad-grid {
        display: grid;
        grid-template-columns: repeat(4, 1fr);
        gap: 16px;
        margin-bottom: 20px;
        padding: 20px;
        background: #0a0a0a;
        border-radius: 12px;
        box-shadow: inset 0 4px 12px rgba(0, 0, 0, 0.5);
    }

    .mpc-info {
        text-align: center;
        color: #666;
        font-size: 0.9em;
        font-family: 'Courier New', monospace;
    }

    .mpc-info p {
        margin: 4px 0;
    }

    @media (max-width: 768px) {
        .mpc-container {
            padding: 12px;
        }

        .pad-grid {
            gap: 8px;
            padding: 12px;
        }

        .mpc-header {
            flex-direction: column;
            gap: 12px;
            align-items: flex-start;
        }

        .mpc-header h2 {
            font-size: 1.4em;
        }

        .control-btn {
            font-size: 0.8em;
            padding: 6px 12px;
        }
    }

    @media (max-width: 480px) {
        .pad-grid {
            grid-template-columns: repeat(4, 1fr);
            gap: 6px;
            padding: 8px;
        }
    }
</style>
