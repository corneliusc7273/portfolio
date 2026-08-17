<script>
	import Topbar from "./Topbar.svelte";

</script>
<style>
    @import url('https://fonts.googleapis.com/css2?family=Work+Sans:ital,wght@0,100..900;1,100..900&display=swap');
    * {
        font-family: "Work Sans", sans-serif;
    }
    :global(html, body) {
        height: 100%;
        background: var(--color-zinc-200);
        overflow-x: hidden;
    }
</style>
<Topbar></Topbar>
<main class="">
    <div class="bg-orange-500 hover:py-12 py-0 duration-200">
        <h1 class="text-8xl font-bold text-zinc-900">cornelius</h1>
        <h1 class="text-8xl font-bold text-zinc-100 ml-24">christian <span class="text-xl font-normal">a.k.a. <i>Vostro</i></span></h1>
    </div>
    <p class="m-4 text-4xl font-light">Hobbyist photographer, programmer, and graphic designer.</p>
    <h1 class="font-bold text-8xl ml-8 text-zinc-800">languages</h1>
    <div class="flex gap-12 m-8 items-center text-zinc-500">
        <div class="flex-1 p-8">
            <img src="/indonesia.png" alt="" srcset="" class="rotate-4 border-4 border-zinc-900 hover:scale-105 duration-200">
            <h2 class="text-3xl font-bold text-center mt-8">Indonesian (Native)</h2>
        </div>
        <div class="flex-1 p-8">
            <img src="/us.png" alt="" srcset="" class="-rotate-8 border-4 border-zinc-900 hover:scale-105 duration-200">
            <h2 class="text-3xl font-bold text-center mt-8">English (B2)</h2>
        </div>
        <div class="flex-1 p-8">
            <img src="/germany.png" alt="" srcset="" class="rotate-8 border-4 border-zinc-900 hover:scale-105 duration-200">
            <h2 class="text-3xl font-bold text-center mt-8">German (A1)</h2>
        </div>
    </div>
    <h1 class="font-bold text-8xl ml-8 text-zinc-800">work experiences</h1>
    <div class="bg-blue-100 border-t-2 border-zinc-900 p-8">
        <h1 class="text-5xl font-bold text-blue-950">tartition 2024 & 2025</h1>
        <p class="font-light text-zinc-500 text-2xl">competition, art fair, and school fair at BPK PENABUR-Tirtamarta Cinere.</p>
    </div>
    <div class="bg-red-100 border-t-2 border-zinc-900 p-8">
        <h1 class="text-5xl font-bold text-red-950">7th grade OSIS</h1>
        <p class="font-light text-zinc-500 text-2xl">Served in the student council (<i>OSIS</i>) in 2023/2024 as documentation division.</p>
    </div>
    <div class="bg-yellow-100 border-t-2 border-b-2 mb-12 border-zinc-900 p-8">
        <h1 class="text-5xl font-bold text-yellow-950">classmeet 2023, 2024, 2025</h1>
        <p class="font-light text-zinc-500 text-2xl">competition, art fair, and school fair at BPK PENABUR-Tirtamarta Cinere.</p>
    </div>
    <h1 class="font-bold text-8xl ml-8 text-zinc-800">achievement & education</h1>
    <div class="bg-orange-500/50 p-1 px-4 text-red-900 flex gap-x-4"><h1 class="font-bold">WRCSO Computer <u><i>Gold Medal</i></u>  </h1>World Robotics & Computer Science Olympiad</div>
    <div class="bg-yellow-500/50 p-1 px-4 mt-4 text-yellow-900 flex"><h1><i class="font-bold">Desain Komunikasi Visual</i></h1><i class="mx-1">BPK PENABUR-Tirtamarta Cinere</i> with average grade of <b class="ml-2">92.00</b></div>
    <div class="bg-green-500/50 p-4 flex mt-4 gap-x-4"></div>
    <div class="bg-blue-500/50 p-4 flex mt-4 gap-x-4"></div>
    <!--div class="ml-4">
        <h2 class="font-bold">SOCIAL MEDIA</h2>
        <a href="https://www.instagram.com/corneliusc.official/" class="">corneliusc.official</a>
    </div-->
</main>