<script>
	import { onMount } from "svelte";
	import { tweened } from "svelte/motion";
	import { cubicOut } from "svelte/easing";



	let bpm_time;
	let srcNode;
	//https://drive.google.com/uc?export=download&id=1abrkBjjJ4MmaubjIBl-yWPi2Fw2qdW9B


	import AudioPlayer, { stopAll, playAll } from './AudioPlayer.svelte'
	import PadController from './PadController.svelte'

  	let audioTracks = [
		"./stems/32elseman/32elseman_P1_S0001/track1.wav",
		"./stems/32elseman/32elseman_P1_S0001/track2.wav",
		"./stems/32elseman/32elseman_P1_S0001/track3.wav",
		"./stems/32elseman/32elseman_P1_S0001/track4.wav",
		"./stems/32elseman/32elseman_P1_S0001/track5.wav",
		"./stems/32elseman/32elseman_P1_S0001/track6.wav",
		"./stems/32elseman/32elseman_P1_S0001/track7.wav",
		"./stems/32elseman/32elseman_P1_S0001/track8.wav"
  ]


	onMount(() => {
		console.log("onMount ")

		console.log("mothefucks");

	});

	const progress = tweened(0, {
		duration: 1,
		easing: cubicOut,
	});


</script>

<main>
	<div class="app-header">
		<h1>SvelTracker</h1>
		<p class="subtitle">MPC-Style Stem Controller</p>
	</div>

	<!-- MPC Pad Controller -->
	<PadController availableStems={audioTracks} />

	<!-- Original Audio Players (Optional - can be hidden or removed) -->
	<div class="legacy-controls">
		<details>
			<summary>Advanced Controls (Legacy)</summary>
			<div class="legacy-content">
				<h3>Pattern time: {bpm_time}</h3>
				<progress value={$progress} />

				<div class="progress-controls">
					<button on:click={() => progress.set(0.5)}> 50% </button>
					<button on:click={() => progress.set(0.75)}> 75% </button>
					<button on:click={() => progress.set(1)}> 100% </button>
					<button on:click={playAll}>play all!</button>
				</div>

				{#each audioTracks as src}
				<AudioPlayer {src} />
				{/each}
			</div>
		</details>
	</div>

</main>

<style>
	main {
		min-height: 100vh;
		background: #0a0a0a;
		padding: 20px;
	}

	.app-header {
		text-align: center;
		margin-bottom: 40px;
		padding: 20px;
	}

	h1 {
		color: #00ff88;
		text-transform: uppercase;
		font-size: 3em;
		font-weight: 700;
		margin: 0;
		font-family: 'Courier New', monospace;
		letter-spacing: 8px;
		text-shadow: 0 0 20px rgba(0, 255, 136, 0.6);
	}

	.subtitle {
		color: #666;
		font-size: 1em;
		margin-top: 8px;
		font-family: 'Courier New', monospace;
		letter-spacing: 2px;
	}

	.legacy-controls {
		max-width: 800px;
		margin: 40px auto 0;
		padding: 20px;
		background: #1a1a1a;
		border-radius: 12px;
		border: 1px solid #333;
	}

	.legacy-controls details {
		color: #666;
	}

	.legacy-controls summary {
		cursor: pointer;
		padding: 12px;
		font-family: 'Courier New', monospace;
		font-size: 1em;
		user-select: none;
		transition: color 0.2s ease;
	}

	.legacy-controls summary:hover {
		color: #00ff88;
	}

	.legacy-content {
		padding: 20px;
		margin-top: 12px;
		border-top: 1px solid #333;
	}

	.legacy-content h3 {
		color: #999;
		font-family: 'Courier New', monospace;
	}

	.progress-controls {
		display: flex;
		gap: 8px;
		justify-content: center;
		flex-wrap: wrap;
		margin: 16px 0;
	}

	.progress-controls button {
		padding: 8px 16px;
		background: #2a2a2a;
		border: 1px solid #444;
		border-radius: 6px;
		color: #999;
		cursor: pointer;
		font-family: 'Courier New', monospace;
		transition: all 0.2s ease;
	}

	.progress-controls button:hover {
		background: #3a3a3a;
		color: #00ff88;
		border-color: #00ff88;
	}

	progress {
		display: block;
		width: 100%;
		margin: 16px 0;
	}

	@media (max-width: 640px) {
		h1 {
			font-size: 2em;
			letter-spacing: 4px;
		}

		.subtitle {
			font-size: 0.9em;
		}

		main {
			padding: 12px;
		}

		.app-header {
			margin-bottom: 20px;
			padding: 12px;
		}
	}
</style>
