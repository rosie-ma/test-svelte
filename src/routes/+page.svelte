<script>
	import { onMount } from 'svelte';
	let searchTerm = '';
	const helpItems = [
		'In-game bonuses and free spins',
		'Crypto deposit still not credited?',
		'EigerX VIP program overview',
		'Achievements and awards'
	];
	$: filteredItems = helpItems.filter(item => item.toLowerCase().includes(searchTerm.toLowerCase().trim()));
</script>

<div class="relative flex flex-col items-center">
	<div class="flex flex-col absolute z-0 w-[400px] h-[704px]">
		<div class="h-[388px] w-[400px] top-layer">
			<div class="h-[388px] w-[400px] absolute z-1 bg-[#24FFBC]"></div>
			<div class="h-[388px] w-[400px] absolute z-2 test"></div>
		</div>
		<div class="w-[400px] h-[316px] bottom-layer bg-[linear-gradient(132.15deg,#211A1A_0%,#212127_95.96%)]"></div>
	</div>
	<div class="z-1 w-[400px] h-[704px] wrapper text-white flex flex-col px-4 py-6 items-center font-sans">
		<div class="flex flex-col w-[368px] gap-[100px] opacity-100 pr-5 pl-5">
			<header class="w-full max-w-md flex justify-between items-center">
				<img class="flex flex-row w-[110.67px] h-8" src="images/logo.png" alt="Logo">
				<div class="flex -space-x-4">
					{#each ['ellipse1.png', 'ellipse2.png', 'ellipse3.png'] as avatar}
						<img class="w-[40px] h-[40px] rounded-full border-2 border-black" src="images/{avatar}" alt="Avatar">
					{/each}
				</div>
			</header>
			<div class="mb-8">
				<p class="font-sans font-bold text-[32px] leading-[38px] tracking-[0px] opacity-70">Hello there</p>
				<p class="font-sf-pro font-bold text-[32px] leading-[38px] tracking-[0px]">How can we help?</p>
			</div>
		</div>
		<button class="w-[368px] h-[74px] flex justify-between items-center px-[20px] py-[16px] mb-[12px] rounded-[10px] border border-[#24FFBC] bg-[#1B1E22] shadow-[0_2px_8px_0_rgba(0,0,0,0.06),0_0_0_1px_rgba(0,0,0,0.08)] opacity-100">
			<div class="flex flex-col text-left">
				<span class="text-white font-bold text-[16px] leading-[21px]">Send us a message</span>
				<span class="text-[#83838D] text-[14px] leading-[21px]">We typically reply within a day</span>
			</div>
			<img alt="Arrow right" class="text-white text-[24px] font-bold" src="images/arrow-right.png">
		</button>
		<div class="w-[368px] h-[229px] flex flex-col gap-[8px] p-[8px] mb-[8px] rounded-[10px] border border-[#15171B] bg-[#0B0B0F] shadow-[0_2px_8px_0_rgba(0,0,0,0.06),0_0_0_1px_rgba(0,0,0,0.08)] opacity-100">
			<div class="w-[352px] h-[41px] flex justify-between items-center px-[12px] py-[10px] rounded-[8px] bg-[#1B1E22] opacity-100">
				<input
					type="text"
					placeholder="Search for help"
					bind:value={searchTerm}
					class="p-0 w-full bg-transparent outline-none border-none text-[#F5F5F5] placeholder-[#F5F5F5]"
				/>
				<img src="images/search-icon.png" alt="Search" class="ml-2 w-[16px] h-[16px] cursor-pointer">
			</div>
			<ul class="w-full max-w-md">
				{#each filteredItems as item}
					<li class="w-[352px] h-[41px] flex justify-between items-center px-[12px] py-[10px] rounded-[8px] opacity-100">
						<span class="text-white font-medium text-[14px] leading-[18px]">{item}</span>
						<img class="text-green-400 text-xl" src="images/menu-arrow.png" alt="Arrow">
					</li>
				{:else}
					<li class="text-center text-gray-400">No results found</li>
				{/each}
			</ul>
		</div>
		<nav class="h-[81px] bottom-0 w-full max-w-md rounded-[8px] bg-[#0B0B0F] border-t border-[#15171B] shadow-[0_0_25px_0_rgba(0,0,0,0.05)] py-2 px-4 flex justify-around items-center">
			{#each [
				{ icon: 'home-icon.png', label: 'Home', color: 'text-[#24FFBC]', weight: 'font-semibold' },
				{ icon: 'messages-icon.png', label: 'Messages', color: 'text-white', weight: 'font-normal' },
				{ icon: 'help-icon.png', label: 'Help', color: 'text-white', weight: 'font-normal' }
			] as navItem}
				<button class="flex flex-col items-center {navItem.color}">
					<img class="h-[24px] w-[24px]" src="images/{navItem.icon}" alt="{navItem.label} icon">
					<span class="font-inter {navItem.weight} text-[14px] leading-[21px] tracking-[0px]">{navItem.label}</span>
				</button>
			{/each}
		</nav>
	</div>
</div>