<script lang="ts">
	import { Button } from '$lib/components/ui/button';
	import * as Card from '$lib/components/ui/card';
	import { Badge } from '$lib/components/ui/badge';
	import { Shield, MessageCircle, Camera, ArrowRight, Sparkles, Zap, Heart, TrendingUp, Lock, BarChart3 } from '@lucide/svelte';
	import { onMount } from 'svelte';

	let isVisible = $state(false);

	onMount(() => {
		isVisible = true;
	});

	function scrollToPlatforms() {
		document.getElementById('platforms')?.scrollIntoView({ behavior: 'smooth' });
	}
</script>

<svelte:head>
	<title>ConvoWrapped — Your Conversations, Unwrapped</title>
	<meta name="description" content="Get beautiful insights from your WhatsApp and Instagram conversations. All processing happens locally on your device." />
</svelte:head>

<div class="min-h-screen bg-[#fafafa]">
	<!-- Navigation -->
	<nav class="fixed top-0 left-0 right-0 z-50 backdrop-blur-xl bg-white/70 border-b border-gray-100/50">
		<div class="max-w-6xl mx-auto px-6 py-4 flex items-center justify-between">
			<div class="flex items-center gap-2.5">
				<div class="w-9 h-9 rounded-xl bg-gradient-to-br from-violet-600 to-fuchsia-600 flex items-center justify-center shadow-lg shadow-violet-500/25">
					<Sparkles class="w-5 h-5 text-white" />
				</div>
				<span class="font-semibold text-lg tracking-tight text-gray-900">ConvoWrapped</span>
			</div>
			<Badge variant="secondary" class="text-xs font-medium bg-violet-100 text-violet-700 hover:bg-violet-100">Beta</Badge>
		</div>
	</nav>

	<!-- Hero Section -->
	<section class="relative pt-28 pb-16 px-6 overflow-hidden min-h-[90vh] flex items-center">
		<!-- Animated background -->
		<div class="absolute inset-0 -z-10">
			<div class="absolute inset-0 bg-gradient-to-b from-white via-violet-50/30 to-fuchsia-50/40"></div>
			
			<!-- Animated gradient orbs -->
			<div class="absolute top-20 left-[10%] w-[500px] h-[500px] bg-gradient-to-br from-violet-400/20 to-transparent rounded-full blur-3xl animate-float"></div>
			<div class="absolute top-40 right-[5%] w-[400px] h-[400px] bg-gradient-to-br from-fuchsia-400/20 to-transparent rounded-full blur-3xl animate-float delay-200"></div>
			<div class="absolute bottom-20 left-[20%] w-[350px] h-[350px] bg-gradient-to-br from-pink-400/15 to-transparent rounded-full blur-3xl animate-float delay-400"></div>
			
			<!-- Grid pattern -->
			<div class="absolute inset-0 bg-[linear-gradient(to_right,#8882_1px,transparent_1px),linear-gradient(to_bottom,#8882_1px,transparent_1px)] bg-[size:60px_60px] [mask-image:radial-gradient(ellipse_50%_50%_at_50%_50%,black,transparent)]"></div>
		</div>

		<!-- Floating decorative elements -->
		<div class="absolute top-32 left-[15%] w-12 h-12 rounded-2xl bg-gradient-to-br from-emerald-400 to-emerald-500 shadow-xl shadow-emerald-500/30 flex items-center justify-center animate-float opacity-80">
			<MessageCircle class="w-6 h-6 text-white" />
		</div>
		<div class="absolute top-48 right-[12%] w-10 h-10 rounded-xl bg-gradient-to-br from-pink-400 to-rose-500 shadow-xl shadow-pink-500/30 flex items-center justify-center animate-float delay-300 opacity-80">
			<Heart class="w-5 h-5 text-white" />
		</div>
		<div class="absolute bottom-32 right-[20%] w-11 h-11 rounded-2xl bg-gradient-to-br from-amber-400 to-orange-500 shadow-xl shadow-amber-500/30 flex items-center justify-center animate-float delay-100 opacity-80">
			<Zap class="w-5 h-5 text-white" />
		</div>
		<div class="absolute bottom-48 left-[8%] w-10 h-10 rounded-xl bg-gradient-to-br from-blue-400 to-indigo-500 shadow-xl shadow-blue-500/30 flex items-center justify-center animate-float delay-500 opacity-80">
			<TrendingUp class="w-5 h-5 text-white" />
		</div>

		<div class="max-w-4xl mx-auto text-center relative">
			<div class="animate-fade-in">
				<Badge variant="outline" class="mb-8 px-5 py-2 text-sm font-medium border-violet-200/60 text-violet-700 bg-white/80 backdrop-blur-sm shadow-sm">
					<Sparkles class="w-4 h-4 mr-2 inline text-violet-500" />
					Discover your chat personality
				</Badge>
			</div>
			
			<h1 class="text-5xl sm:text-6xl md:text-7xl lg:text-8xl font-bold tracking-tighter text-gray-900 animate-fade-in-up opacity-0 leading-[0.95]" style="animation-delay: 100ms; animation-fill-mode: forwards;">
				Your Conversations,
				<br />
				<span class="bg-gradient-to-r from-violet-600 via-fuchsia-500 to-pink-500 bg-clip-text text-transparent animate-gradient bg-[length:200%_auto]">
					Unwrapped
				</span>
			</h1>
			
			<p class="mt-8 text-lg sm:text-xl text-gray-500 max-w-xl mx-auto leading-relaxed animate-fade-in-up opacity-0 font-medium" style="animation-delay: 200ms; animation-fill-mode: forwards;">
				Beautiful insights and stats from your conversations. 
				Who texts first, peak hours, emoji trends, and more.
			</p>

			<div class="mt-12 flex flex-col sm:flex-row items-center justify-center gap-4 animate-fade-in-up opacity-0" style="animation-delay: 300ms; animation-fill-mode: forwards;">
				<Button 
					size="lg" 
					onclick={scrollToPlatforms}
					class="group rounded-full px-8 py-6 text-base font-semibold bg-gradient-to-r from-violet-600 to-fuchsia-600 hover:from-violet-700 hover:to-fuchsia-700 shadow-xl shadow-violet-500/30 transition-all duration-300 hover:shadow-2xl hover:shadow-violet-500/40 hover:-translate-y-1 hover:scale-105"
				>
					Get Started
					<ArrowRight class="w-4 h-4 ml-2 group-hover:translate-x-1 transition-transform" />
				</Button>
				<span class="text-sm text-gray-400 font-medium">Free & Private</span>
			</div>
		</div>
	</section>

	<!-- Privacy Banner -->
	<section class="py-6 px-6 animate-fade-in-up opacity-0" style="animation-delay: 400ms; animation-fill-mode: forwards;">
		<div class="max-w-2xl mx-auto">
			<div class="relative group flex items-center justify-center gap-4 px-8 py-5 rounded-2xl bg-gradient-to-r from-emerald-50 via-teal-50 to-cyan-50 border border-emerald-200/60 shadow-sm hover:shadow-md hover:shadow-emerald-500/10 transition-all duration-300">
				<!-- Subtle animated border -->
				<div class="absolute inset-0 rounded-2xl bg-gradient-to-r from-emerald-400/20 via-teal-400/20 to-cyan-400/20 opacity-0 group-hover:opacity-100 transition-opacity duration-500 blur-sm"></div>
				
				<div class="relative flex items-center gap-4">
					<div class="flex-shrink-0 w-12 h-12 rounded-xl bg-gradient-to-br from-emerald-400 to-teal-500 flex items-center justify-center shadow-lg shadow-emerald-500/30 group-hover:scale-105 transition-transform duration-300">
						<Lock class="w-5 h-5 text-white" />
					</div>
					<div>
						<p class="text-sm sm:text-base text-emerald-800 font-semibold">
							Your data stays yours.
						</p>
						<p class="text-sm text-emerald-600/90">
							Everything is processed locally — nothing ever leaves your device.
						</p>
					</div>
				</div>
			</div>
		</div>
	</section>

	<!-- Platform Selection -->
	<section id="platforms" class="py-24 px-6 scroll-mt-20 relative">
		<!-- Section background -->
		<div class="absolute inset-0 -z-10 bg-gradient-to-b from-transparent via-gray-50/50 to-transparent"></div>
		
		<div class="max-w-4xl mx-auto">
			<div class="text-center mb-16 animate-fade-in-up opacity-0" style="animation-delay: 500ms; animation-fill-mode: forwards;">
				<Badge variant="outline" class="mb-6 px-4 py-1.5 text-sm font-medium border-gray-200 text-gray-600 bg-white/80">
					<BarChart3 class="w-3.5 h-3.5 mr-1.5 inline" />
					Supported platforms
				</Badge>
				<h2 class="text-4xl sm:text-5xl font-bold tracking-tight text-gray-900">
					Choose your platform
				</h2>
				<p class="mt-4 text-lg text-gray-500 font-medium max-w-md mx-auto">
					Select where you want to import your chat history from
				</p>
			</div>

			<div class="grid md:grid-cols-2 gap-8 animate-fade-in-up opacity-0" style="animation-delay: 600ms; animation-fill-mode: forwards;">
				<!-- WhatsApp Card -->
				<a href="/analyze/whatsapp" class="group block">
					<div class="relative h-full p-8 rounded-3xl bg-white border border-gray-100/80 shadow-sm hover:shadow-2xl hover:shadow-emerald-500/15 transition-all duration-500 hover:-translate-y-3 cursor-pointer overflow-hidden">
						<!-- Animated border gradient -->
						<div class="absolute inset-0 rounded-3xl bg-gradient-to-br from-whatsapp/20 via-transparent to-emerald-400/20 opacity-0 group-hover:opacity-100 transition-opacity duration-500"></div>
						<div class="absolute inset-[1px] rounded-[22px] bg-white group-hover:bg-gradient-to-br group-hover:from-white group-hover:to-emerald-50/80 transition-all duration-500"></div>
						
						<!-- Decorative glow -->
						<div class="absolute -top-24 -right-24 w-48 h-48 bg-gradient-to-br from-whatsapp/40 to-emerald-400/20 rounded-full blur-3xl opacity-0 group-hover:opacity-100 transition-all duration-700 group-hover:scale-150"></div>
						
						<div class="relative">
							<div class="w-16 h-16 rounded-2xl bg-gradient-to-br from-whatsapp to-emerald-600 flex items-center justify-center shadow-xl shadow-emerald-500/30 group-hover:scale-110 group-hover:rotate-3 transition-all duration-500 group-hover:shadow-2xl group-hover:shadow-emerald-500/40">
								<MessageCircle class="w-8 h-8 text-white" />
							</div>
							
							<h3 class="mt-6 text-2xl font-bold text-gray-900 group-hover:text-emerald-700 transition-colors duration-300">
								WhatsApp
							</h3>
							
							<p class="mt-3 text-gray-500 leading-relaxed">
								Import your WhatsApp chat exports and discover patterns in your messaging habits.
							</p>
							
							<div class="mt-6 inline-flex items-center text-sm font-semibold text-emerald-600 group-hover:text-emerald-700 group-hover:gap-3 transition-all duration-300">
								Analyze chats
								<ArrowRight class="w-4 h-4 ml-2 group-hover:translate-x-2 transition-transform duration-300" />
							</div>
						</div>
					</div>
				</a>

				<!-- Instagram Card -->
				<a href="/analyze/instagram" class="group block">
					<div class="relative h-full p-8 rounded-3xl bg-white border border-gray-100/80 shadow-sm hover:shadow-2xl hover:shadow-pink-500/15 transition-all duration-500 hover:-translate-y-3 cursor-pointer overflow-hidden">
						<!-- Animated border gradient -->
						<div class="absolute inset-0 rounded-3xl bg-gradient-to-br from-instagram-purple/20 via-instagram-pink/10 to-instagram-orange/20 opacity-0 group-hover:opacity-100 transition-opacity duration-500"></div>
						<div class="absolute inset-[1px] rounded-[22px] bg-white group-hover:bg-gradient-to-br group-hover:from-white group-hover:to-pink-50/80 transition-all duration-500"></div>
						
						<!-- Decorative glow -->
						<div class="absolute -top-24 -right-24 w-48 h-48 bg-gradient-to-br from-instagram-pink/40 to-instagram-purple/20 rounded-full blur-3xl opacity-0 group-hover:opacity-100 transition-all duration-700 group-hover:scale-150"></div>
						
						<div class="relative">
							<div class="w-16 h-16 rounded-2xl bg-gradient-to-br from-instagram-purple via-instagram-pink to-instagram-orange flex items-center justify-center shadow-xl shadow-pink-500/30 group-hover:scale-110 group-hover:-rotate-3 transition-all duration-500 group-hover:shadow-2xl group-hover:shadow-pink-500/40">
								<Camera class="w-8 h-8 text-white" />
							</div>
							
							<h3 class="mt-6 text-2xl font-bold text-gray-900 group-hover:text-pink-600 transition-colors duration-300">
								Instagram
							</h3>
							
							<p class="mt-3 text-gray-500 leading-relaxed">
								Analyze your Instagram DMs and see insights about your conversations.
							</p>
							
							<div class="mt-6 inline-flex items-center text-sm font-semibold text-pink-600 group-hover:text-pink-700 group-hover:gap-3 transition-all duration-300">
								Analyze DMs
								<ArrowRight class="w-4 h-4 ml-2 group-hover:translate-x-2 transition-transform duration-300" />
							</div>
						</div>
					</div>
				</a>
			</div>
		</div>
	</section>

	<!-- Footer -->
	<footer class="py-16 px-6 border-t border-gray-100 bg-gradient-to-b from-white to-gray-50/50">
		<div class="max-w-4xl mx-auto">
			<div class="flex flex-col items-center text-center">
				<div class="flex items-center gap-3 mb-4">
					<div class="w-10 h-10 rounded-xl bg-gradient-to-br from-violet-600 to-fuchsia-600 flex items-center justify-center shadow-lg shadow-violet-500/25">
						<Sparkles class="w-5 h-5 text-white" />
					</div>
					<span class="font-bold text-xl text-gray-900">ConvoWrapped</span>
				</div>
				<p class="text-sm text-gray-500 max-w-sm">
					Discover insights from your conversations. Built with privacy at its core.
				</p>
				<div class="mt-6 flex items-center gap-6 text-xs text-gray-400">
					<span class="flex items-center gap-1.5">
						<Lock class="w-3.5 h-3.5" />
						100% Private
					</span>
					<span class="w-1 h-1 rounded-full bg-gray-300"></span>
					<span>No data collected</span>
					<span class="w-1 h-1 rounded-full bg-gray-300"></span>
					<span>Free forever</span>
				</div>
			</div>
			<div class="mt-10 pt-6 border-t border-gray-100 text-center">
				<p class="text-xs text-gray-400">Made with care. Your privacy matters.</p>
			</div>
		</div>
	</footer>
</div>
