<script lang="ts">
	import { Button } from '$lib/components/ui/button';
	import { Badge } from '$lib/components/ui/badge';
	import { MessageCircle, ArrowLeft, Upload, FileText, Shield, CheckCircle2, Zap } from '@lucide/svelte';
	import { onMount } from 'svelte';

	let isDragging = $state(false);
	let isVisible = $state(false);
	let fileInput: HTMLInputElement;

	onMount(() => {
		isVisible = true;
	});

	function handleDragOver(e: DragEvent) {
		e.preventDefault();
		isDragging = true;
	}

	function handleDragLeave() {
		isDragging = false;
	}

	function handleDrop(e: DragEvent) {
		e.preventDefault();
		isDragging = false;
		// Handle file drop - to be implemented
	}

	function triggerFileInput() {
		fileInput?.click();
	}
</script>

<svelte:head>
	<title>WhatsApp Analysis — ConvoWrapped</title>
	<meta name="description" content="Analyze your WhatsApp conversations and get beautiful insights." />
</svelte:head>

<div class="min-h-screen bg-[#fafafa] relative overflow-hidden">
	<!-- Background decorations -->
	<div class="absolute inset-0 -z-10">
		<div class="absolute inset-0 bg-gradient-to-br from-emerald-50/50 via-white to-teal-50/30"></div>
		<div class="absolute top-0 right-0 w-[600px] h-[600px] bg-gradient-to-br from-whatsapp/10 to-emerald-400/5 rounded-full blur-3xl -translate-y-1/2 translate-x-1/4"></div>
		<div class="absolute bottom-0 left-0 w-[400px] h-[400px] bg-gradient-to-tr from-teal-400/10 to-transparent rounded-full blur-3xl translate-y-1/2 -translate-x-1/4"></div>
	</div>

	<!-- Header -->
	<header class="px-6 py-6 relative">
		<div class="max-w-4xl mx-auto flex items-center justify-between">
			<a href="/" class="inline-flex items-center gap-2 text-sm text-gray-500 hover:text-gray-900 transition-colors font-medium group">
				<ArrowLeft class="w-4 h-4 group-hover:-translate-x-1 transition-transform" />
				Back to home
			</a>
			<Badge variant="secondary" class="bg-emerald-100 text-emerald-700 font-medium">
				<Shield class="w-3 h-3 mr-1.5" />
				100% Private
			</Badge>
		</div>
	</header>

	<!-- Main Content -->
	<main class="px-6 py-12 relative">
		<div class="max-w-2xl mx-auto">
			<!-- Icon and Title -->
			<div class="text-center mb-10">
				<div class="relative inline-block">
					<div class="w-24 h-24 rounded-3xl bg-gradient-to-br from-whatsapp to-emerald-600 flex items-center justify-center mx-auto shadow-2xl shadow-emerald-500/30">
						<MessageCircle class="w-12 h-12 text-white" />
					</div>
					<!-- Floating badge -->
					<div class="absolute -top-2 -right-2 w-8 h-8 rounded-full bg-white shadow-lg flex items-center justify-center">
						<CheckCircle2 class="w-5 h-5 text-emerald-500" />
					</div>
				</div>
				
				<h1 class="mt-8 text-4xl sm:text-5xl font-bold tracking-tight text-gray-900">
					WhatsApp Analysis
				</h1>
				
				<p class="mt-4 text-lg text-gray-500 max-w-md mx-auto">
					Upload your chat export to discover insights. Your data never leaves your device.
				</p>
			</div>

			<!-- Upload Zone -->
			<input type="file" bind:this={fileInput} accept=".txt,.zip" class="hidden" />
			<div 
				class="relative group"
				role="button"
				tabindex="0"
				onclick={triggerFileInput}
				onkeydown={(e) => e.key === 'Enter' && triggerFileInput()}
				ondragover={handleDragOver}
				ondragleave={handleDragLeave}
				ondrop={handleDrop}
			>
				<!-- Animated border -->
				<div class="absolute -inset-0.5 rounded-[26px] bg-gradient-to-r from-whatsapp via-emerald-400 to-teal-400 opacity-0 group-hover:opacity-100 blur transition-all duration-500 {isDragging ? 'opacity-100' : ''}"></div>
				
				<div 
					class="relative p-12 rounded-3xl border-2 border-dashed transition-all duration-300 cursor-pointer bg-white
						{isDragging 
							? 'border-whatsapp bg-gradient-to-br from-emerald-50 to-teal-50 scale-[1.01]' 
							: 'border-gray-200 hover:border-emerald-300'}"
				>
					<!-- Glow effect on hover -->
					<div class="absolute inset-0 rounded-3xl bg-gradient-to-br from-whatsapp/5 via-transparent to-emerald-400/5 opacity-0 group-hover:opacity-100 transition-opacity duration-500"></div>
					
					<div class="relative text-center">
						<div class="w-18 h-18 rounded-2xl bg-gradient-to-br from-gray-100 to-gray-50 flex items-center justify-center mx-auto mb-6 group-hover:scale-110 group-hover:bg-gradient-to-br group-hover:from-emerald-100 group-hover:to-teal-50 transition-all duration-500 {isDragging ? 'scale-110 from-emerald-100 to-teal-50 animate-pulse' : ''}">
							<Upload class="w-9 h-9 text-gray-400 group-hover:text-emerald-500 transition-colors duration-300 {isDragging ? 'text-emerald-500' : ''}" />
						</div>
						
						<p class="text-xl font-semibold text-gray-800">
							{isDragging ? 'Drop your file here' : 'Drop your chat export here'}
						</p>
						<p class="mt-3 text-sm text-gray-400">
							or <button type="button" class="text-emerald-600 font-semibold hover:text-emerald-700 hover:underline underline-offset-2 transition-colors">browse files</button>
						</p>
						
						<div class="mt-8 flex items-center justify-center gap-2 text-xs text-gray-400 bg-gray-50 rounded-full px-4 py-2 mx-auto w-fit">
							<FileText class="w-3.5 h-3.5" />
							<span>Supports .txt and .zip files</span>
						</div>
					</div>
				</div>
			</div>

			<!-- Help Section -->
			<div class="mt-8 text-center">
				<Button variant="ghost" class="rounded-full text-gray-500 hover:text-emerald-700 hover:bg-emerald-50 font-medium">
					How to export WhatsApp chats?
					<ArrowLeft class="w-4 h-4 ml-2 rotate-[135deg]" />
				</Button>
			</div>

			<!-- Features -->
			<div class="mt-20 grid grid-cols-3 gap-4">
				{#each [
					{ icon: Shield, label: 'Private', desc: 'Data stays local', color: 'emerald' },
					{ icon: Zap, label: 'Instant', desc: 'Quick analysis', color: 'amber' },
					{ icon: CheckCircle2, label: 'Free', desc: 'No sign up', color: 'blue' }
				] as feature, i}
					<div 
						class="group text-center p-5 rounded-2xl bg-white border border-gray-100 hover:border-gray-200 hover:shadow-lg hover:-translate-y-1 transition-all duration-300 cursor-default"
						style="animation: fade-in 0.5s ease-out forwards; animation-delay: {600 + i * 100}ms; opacity: 0;"
					>
						<div class="w-11 h-11 rounded-xl bg-gradient-to-br from-{feature.color}-100 to-{feature.color}-50 flex items-center justify-center mx-auto mb-3 group-hover:scale-110 transition-transform duration-300
							{feature.color === 'emerald' ? 'from-emerald-100 to-emerald-50' : ''}
							{feature.color === 'amber' ? 'from-amber-100 to-amber-50' : ''}
							{feature.color === 'blue' ? 'from-blue-100 to-blue-50' : ''}
						">
							<feature.icon class="w-5 h-5 
								{feature.color === 'emerald' ? 'text-emerald-600' : ''}
								{feature.color === 'amber' ? 'text-amber-600' : ''}
								{feature.color === 'blue' ? 'text-blue-600' : ''}
							" />
						</div>
						<p class="font-semibold text-gray-900">{feature.label}</p>
						<p class="text-xs text-gray-500 mt-1">{feature.desc}</p>
					</div>
				{/each}
			</div>
		</div>
	</main>
</div>
