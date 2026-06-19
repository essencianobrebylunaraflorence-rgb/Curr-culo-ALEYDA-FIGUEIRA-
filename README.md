<!DOCTYPE html>
<html lang="pt-PT">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Aleyda Figueira | Ateliê Intelectual</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <link href="https://fonts.googleapis.com/css2?family=Inter:wght@100;200;300;400;500;600;700&family=Bodoni+Moda:ital,opsz,wght@0,6..96,400..900;1,6..96,400..900&display=swap" rel="stylesheet">
    <style>
        :root {
            --primary: #3E2723;
            --bg: #EFEBE9;
            --accent: #917C5D;
            --body-font-size: 13px;
        }

        body {
            font-family: 'Inter', sans-serif;
            background-color: var(--bg);
            color: var(--primary);
            overflow-x: hidden;
            -webkit-font-smoothing: antialiased;
            font-size: var(--body-font-size);
        }

        .font-serif { font-family: 'Bodoni Moda', serif; }

        /* Padronização do corpo de texto */
        p, li, span:not(.title-span), div:not(.title-div) {
            font-size: var(--body-font-size) !important;
            line-height: 1.7;
        }

        /* Títulos */
        h1 { font-size: 2.5rem !important; letter-spacing: -0.02em; }
        .shutter-text { font-size: 1.875rem !important; }
        
        /* Scrollbar Premium */
        .custom-scrollbar::-webkit-scrollbar { width: 3px; }
        .custom-scrollbar::-webkit-scrollbar-thumb { background: rgba(62, 39, 35, 0.15); border-radius: 10px; }

        /* Loader */
        .shutter-left, .shutter-right { transition: transform 1.2s cubic-bezier(0.87, 0, 0.13, 1); }
        .shutter-open-left { transform: translateX(-100%); }
        .shutter-open-right { transform: translateX(100%); }

        /* Efeitos de Vidro e Luz */
        .crystal-glass {
            background: rgba(255, 255, 255, 0.4);
            backdrop-filter: blur(25px);
            -webkit-backdrop-filter: blur(25px);
        }

        @keyframes pulse-luxury {
            0%, 100% { box-shadow: 0 0 10px rgba(62, 39, 35, 0.1); transform: scale(1); }
            50% { box-shadow: 0 0 30px rgba(62, 39, 35, 0.2); transform: scale(1.002); }
        }
        .animate-pulse-luxury { animation: pulse-luxury 5s ease-in-out infinite; }

        @keyframes shimmer {
            0% { background-position: -200% center; }
            100% { background-position: 200% center; }
        }
        .shimmer-tech {
            background: linear-gradient(90deg, #3E2723 0%, #917C5D 45%, #ffffff 50%, #917C5D 55%, #3E2723 100%);
            background-size: 200% auto;
            -webkit-background-clip: text;
            -webkit-text-fill-color: transparent;
            animation: shimmer 6s linear infinite;
        }

        .brilho-cristalino {
            position: absolute;
            top: -150%; left: -150%; width: 300%; height: 300%;
            background: linear-gradient(45deg, transparent 45%, rgba(255, 255, 255, 0.1) 50%, transparent 55%);
            animation: crystal-move 12s linear infinite;
        }
        @keyframes crystal-move { 0% { transform: translate(0, 0); } 100% { transform: translate(100%, 100%); } }

        .hidden-app { display: none; }
        .fade-in { animation: fadeIn 1.5s forwards; }
        @keyframes fadeIn { from { opacity: 0; } to { opacity: 1; } }

        .shadow-premium { box-shadow: 0 10px 40px -15px rgba(62, 39, 35, 0.2); }
        
        .cv-content h4 {
            font-family: 'Bodoni Moda', serif;
            letter-spacing: 0.1em;
            text-transform: uppercase;
            border-bottom: 1px solid rgba(62, 39, 35, 0.08);
            padding-bottom: 0.75rem;
            margin-top: 2.5rem;
            margin-bottom: 1.25rem;
            font-size: 11px !important;
            font-weight: 700;
            color: var(--accent);
        }
    </style>
</head>
<body>

    <!-- 1. Loader (Shutters) -->
    <div id="loader" class="fixed inset-0 z-[100] flex pointer-events-none">
        <div id="shutter-left" class="flex-1 bg-[#3E2723] shutter-left flex items-center justify-end pr-3">
            <span class="font-serif shutter-text text-[#EFEBE9] tracking-[0.5em] uppercase whitespace-nowrap">Aleyda</span>
        </div>
        <div id="shutter-right" class="flex-1 bg-[#3E2723] shutter-right flex items-center justify-start pl-3">
            <span class="font-serif shutter-text text-[#EFEBE9] tracking-[0.5em] uppercase whitespace-nowrap">Figueira</span>
        </div>
    </div>

    <!-- 2. Mensagem de Boas-Vindas -->
    <div id="welcome-screen" class="fixed inset-0 z-50 flex flex-col items-center justify-center px-10 text-center bg-[#EFEBE9] hidden-app">
        <div class="max-w-2xl space-y-10 fade-in">
            <div class="space-y-4">
                <h2 class="text-[9px] uppercase tracking-[0.6em] text-stone-400 font-bold">Início • Ateliê</h2>
                <p class="text-2xl md:text-3xl font-serif text-[#3E2723] italic leading-tight">
                    Onde Estratégia Encontra Estética.<br>Onde Execução Se Torna Experiência.
                </p>
            </div>
            <div class="space-y-6 font-light text-stone-600">
                <p>Empresas que desejam elevar o atendimento, otimizar processos e garantir a execução impecável dos seus projetos precisam de rigor, clareza e visão.</p>
                <p>Esta página apresenta quem sou, como atuo e de que forma o meu ateliê intelectual transforma atendimento, direção criativa e gestão de projetos em estruturas sólidas, eficientes e visualmente memoráveis.</p>
                <p class="font-serif italic text-lg text-[#3E2723]">Bem-vindo ao ponto onde profundidade conceptual, estética editorial e excelência operacional se unem.</p>
            </div>
            <div class="pt-6">
                <button onclick="enterApp()" class="px-14 py-5 border border-[#3E2723] text-[9px] uppercase tracking-[0.5em] font-bold hover:bg-[#3E2723] hover:text-[#EFEBE9] transition-all duration-700 flex items-center gap-8 mx-auto group">
                    Entrar no Ateliê
                    <svg xmlns="http://www.w3.org/2000/svg" width="14" height="14" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.2" stroke-linecap="round" stroke-linejoin="round" class="group-hover:translate-x-2 transition-transform"><path d="M5 12h14m-7-7 7 7-7 7"/></svg>
                </button>
            </div>
        </div>
    </div>

    <!-- 3. Perfil Profissional Principal -->
    <div id="main-app" class="relative z-10 max-w-lg mx-auto px-8 py-20 flex flex-col min-h-screen hidden-app">
        <header class="mb-20 text-center relative">
            <div class="flex justify-center mb-10">
                <div class="w-px h-16 bg-gradient-to-b from-transparent via-stone-300 to-transparent"></div>
            </div>
            <h2 class="text-[8px] uppercase tracking-[0.6em] text-stone-400 font-light mb-8">
                Ateliê Intelectual • ALEYDA FIGUEIRA
            </h2>
            <h1 class="font-extralight tracking-tight text-[#3E2723] mb-10 font-serif uppercase">
                ALEYDA FIGUEIRA
            </h1>
            <div class="text-[9px] tracking-[0.4em] text-stone-500 font-light mb-8 flex flex-wrap items-center justify-center gap-4">
                <span class="whitespace-nowrap uppercase title-span">designer gráfica editorial</span>
                <div class="w-1 h-1 rounded-full bg-stone-300 hidden md:block title-div"></div>
                <span class="whitespace-nowrap uppercase title-span">diretora estética</span>
            </div>
            <p class="text-[8px] uppercase tracking-[0.4em] text-stone-300 font-light italic">
                Fundadora da marca Lunara Florence
            </p>
        </header>

        <main class="grid grid-cols-1 gap-5 flex-grow relative">
            
            <!-- Botões Principais com Ícones Unificados (Traço 1.2) -->
            <button onclick="openModal('curriculo')" class="group relative flex items-center justify-between p-7 bg-white/40 border border-white rounded-3xl transition-all duration-700 hover:bg-white/60 hover:shadow-2xl hover:-translate-y-1">
                <div class="flex items-center gap-6">
                    <div class="w-12 h-12 rounded-full bg-white flex items-center justify-center text-stone-400 group-hover:text-[#3E2723] transition-all duration-500">
                        <svg xmlns="http://www.w3.org/2000/svg" width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.2" stroke-linecap="round" stroke-linejoin="round"><path d="M14 2H6a2 2 0 0 0-2 2v16a2 2 0 0 0 2 2h12a2 2 0 0 0 2-2V8z"/><polyline points="14 2 14 8 20 8"/><line x1="16" y1="13" x2="8" y2="13"/><line x1="16" y1="17" x2="8" y2="17"/><line x1="10" y1="9" x2="8" y2="9"/></svg>
                    </div>
                    <div class="text-left">
                        <span class="block font-bold tracking-[0.2em] uppercase text-[#3E2723] font-serif" style="font-size: 11px !important;">Currículo Profissional</span>
                        <span class="block uppercase tracking-widest opacity-40" style="font-size: 8px !important;">Trajetória na íntegra</span>
                    </div>
                </div>
                <svg xmlns="http://www.w3.org/2000/svg" width="14" height="14" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.2" stroke-linecap="round" stroke-linejoin="round" class="text-stone-300 group-hover:text-stone-500 group-hover:translate-x-1 transition-all"><path d="m9 18 6-6-6-6"/></svg>
            </button>

            <button onclick="openModal('perfil')" class="group relative flex items-center justify-between p-7 bg-white/30 backdrop-blur-md border border-white/40 rounded-3xl transition-all duration-700 hover:bg-white/60 hover:shadow-2xl hover:-translate-y-1">
                <div class="flex items-center gap-6">
                    <div class="w-12 h-12 rounded-full bg-white flex items-center justify-center text-stone-400 group-hover:text-[#3E2723] transition-all duration-500">
                        <svg xmlns="http://www.w3.org/2000/svg" width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.2" stroke-linecap="round" stroke-linejoin="round"><path d="M19 21v-2a4 4 0 0 0-4-4H9a4 4 0 0 0-4 4v2"/><circle cx="12" cy="7" r="4"/></svg>
                    </div>
                    <span class="font-light tracking-[0.2em] uppercase text-stone-500 group-hover:text-[#3E2723] font-serif" style="font-size: 11px !important;">Perfil & Lema</span>
                </div>
                <svg xmlns="http://www.w3.org/2000/svg" width="14" height="14" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.2" stroke-linecap="round" stroke-linejoin="round" class="text-stone-300 group-hover:text-stone-500 group-hover:translate-x-1 transition-all"><path d="m9 18 6-6-6-6"/></svg>
            </button>

            <button onclick="openModal('atuacao')" class="group relative flex items-center justify-between p-7 bg-white/30 backdrop-blur-md border border-white/40 rounded-3xl transition-all duration-700 hover:bg-white/60 hover:shadow-2xl hover:-translate-y-1">
                <div class="flex items-center gap-6">
                    <div class="w-12 h-12 rounded-full bg-white flex items-center justify-center text-stone-400 group-hover:text-[#3E2723] transition-all duration-500">
                        <svg xmlns="http://www.w3.org/2000/svg" width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.2" stroke-linecap="round" stroke-linejoin="round"><circle cx="12" cy="12" r="10"/><path d="m16.24 7.76-1.42 5.66-5.66 1.42 1.42-5.66 5.66-1.42Z"/></svg>
                    </div>
                    <span class="font-light tracking-[0.2em] uppercase text-stone-500 group-hover:text-[#3E2723] font-serif" style="font-size: 11px !important;">Atuação Profissional</span>
                </div>
                <svg xmlns="http://www.w3.org/2000/svg" width="14" height="14" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.2" stroke-linecap="round" stroke-linejoin="round" class="text-stone-300 group-hover:text-stone-500 group-hover:translate-x-1 transition-all"><path d="m9 18 6-6-6-6"/></svg>
            </button>

            <button onclick="openModal('tecnologia')" class="group relative flex items-center justify-between p-7 bg-white/30 backdrop-blur-md border border-white/40 rounded-3xl transition-all duration-700 hover:bg-white/60 hover:shadow-2xl hover:-translate-y-1">
                <div class="flex items-center gap-6">
                    <div class="w-12 h-12 rounded-full bg-white flex items-center justify-center text-stone-400 group-hover:text-[#3E2723] transition-all duration-500">
                        <svg xmlns="http://www.w3.org/2000/svg" width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.2" stroke-linecap="round" stroke-linejoin="round"><rect x="4" y="4" width="16" height="16" rx="2"/><rect x="9" y="9" width="6" height="6"/><path d="M15 2v2"/><path d="M15 20v2"/><path d="M2 15h2"/><path d="M2 9h2"/><path d="M20 15h2"/><path d="M20 9h2"/><path d="M9 2v2"/><path d="M9 20v2"/></svg>
                    </div>
                    <span class="font-light tracking-[0.2em] uppercase text-stone-500 group-hover:text-[#3E2723] font-serif" style="font-size: 11px !important;">IA Aplicada</span>
                </div>
                <svg xmlns="http://www.w3.org/2000/svg" width="14" height="14" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.2" stroke-linecap="round" stroke-linejoin="round" class="text-stone-300 group-hover:text-stone-500 group-hover:translate-x-1 transition-all"><path d="m9 18 6-6-6-6"/></svg>
            </button>

            <button onclick="openModal('manifesto')" class="group relative flex items-center justify-between p-7 bg-white/30 backdrop-blur-md border border-white/40 rounded-3xl transition-all duration-700 hover:bg-white/60 hover:shadow-2xl hover:-translate-y-1">
                <div class="flex items-center gap-6">
                    <div class="w-12 h-12 rounded-full bg-white flex items-center justify-center text-stone-400 group-hover:text-[#3E2723] transition-all duration-500">
                        <svg xmlns="http://www.w3.org/2000/svg" width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.2" stroke-linecap="round" stroke-linejoin="round"><path d="M3 21c3 0 7-1 7-8V5c0-1.25-.756-2.017-2-2H4c-1.25 0-2 .75-2 1.972V11c0 3 1 7 8 7m12 3c-3 0-7-1-7-8V5c0-1.25.756-2.017 2-2h4c1.25 0 2 .75 2 1.972V11c0 3-1 7-8 7"/></svg>
                    </div>
                    <span class="font-light tracking-[0.2em] uppercase text-stone-500 group-hover:text-[#3E2723] font-serif" style="font-size: 11px !important;">O Manifesto</span>
                </div>
                <svg xmlns="http://www.w3.org/2000/svg" width="14" height="14" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.2" stroke-linecap="round" stroke-linejoin="round" class="text-stone-300 group-hover:text-stone-500 group-hover:translate-x-1 transition-all"><path d="m9 18 6-6-6-6"/></svg>
            </button>

            <!-- BOTÃO CTA PREMIUM RECTANGULAR -->
            <button onclick="toggleCollabModal(true)" class="mt-8 w-full p-7 bg-[#3E2723] text-[#EFEBE9] rounded-none shadow-premium animate-pulse-luxury hover:bg-[#2D1B19] transition-all duration-700 flex items-center justify-center group overflow-hidden relative border-t border-white/10">
                <div class="absolute inset-0 bg-gradient-to-r from-transparent via-white/5 to-transparent -translate-x-full group-hover:translate-x-full transition-transform duration-[1500ms]"></div>
                <span class="text-[10px] uppercase tracking-[0.6em] font-bold">Quero colaborar contigo</span>
            </button>

            <!-- Infraestrutura Técnica -->
            <section class="mt-12 mb-4 px-2 text-center overflow-hidden">
                <span class="text-[8px] uppercase tracking-[0.6em] text-stone-300 mb-6 block font-bold">Infraestrutura Técnica</span>
                <div class="crystal-glass p-14 rounded-[2.5rem] relative overflow-hidden flex items-center justify-center min-h-[160px] shadow-sm border border-white/50">
                    <div class="brilho-cristalino"></div>
                    <div id="tech-carousel" class="h-20 flex items-center justify-center relative w-full z-10"></div>
                </div>
            </section>
        </main>

        <footer class="mt-20 pb-12">
            <div class="flex flex-col items-center gap-10">
                <div class="bg-white/50 backdrop-blur-2xl border border-white/80 rounded-full px-8 py-4 flex items-center gap-12 shadow-xl">
                    <button onclick="showSimpleContact('tel', '+351 938 314 308')" class="p-2 text-stone-500 hover:text-[#3E2723] transition-colors">
                        <svg xmlns="http://www.w3.org/2000/svg" width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.2" stroke-linecap="round" stroke-linejoin="round"><path d="M22 16.92v3a2 2 0 0 1-2.18 2 19.79 19.79 0 0 1-8.63-3.07 19.5 19.5 0 0 1-6-6 19.79 19.79 0 0 1-3.07-8.67A2 2 0 0 1 4.11 2h3a2 2 0 0 1 2 1.72 12.84 12.84 0 0 0 .7 2.81 2 2 0 0 1-.45 2.11L8.09 9.91a16 16 0 0 0 6 6l1.27-1.27a2 2 0 0 1 2.11-.45 12.84 12.84 0 0 0 2.81.7A2 2 0 0 1 22 16.92z"/></svg>
                    </button>
                    <button onclick="showSimpleContact('email', 'aleydafigueira66@gmail.com')" class="p-2 text-stone-500 hover:text-[#3E2723] transition-colors">
                        <svg xmlns="http://www.w3.org/2000/svg" width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.2" stroke-linecap="round" stroke-linejoin="round"><rect width="20" height="16" x="2" y="4" rx="2"/><path d="m22 7-8.97 5.7a1.94 1.94 0 0 1-2.06 0L2 7"/></svg>
                    </button>
                    <a href="https://instagram.com/lunaraflorenceoficial" target="_blank" class="p-2 text-stone-500 hover:text-[#3E2723] transition-colors">
                        <svg xmlns="http://www.w3.org/2000/svg" width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.2" stroke-linecap="round" stroke-linejoin="round"><rect width="20" height="20" x="2" y="2" rx="5" ry="5"/><path d="M16 11.37A4 4 0 1 1 12.63 8 4 4 0 0 1 16 11.37z"/><line x1="17.5" x2="17.51" y1="6.5" y2="6.5"/></svg>
                    </a>
                </div>
                <div class="text-center space-y-3">
                    <p class="text-[8px] uppercase tracking-[0.5em] opacity-40">Profundo • Autoral • Editorial</p>
                    <p class="uppercase opacity-10 font-bold" style="font-size: 7px !important;">Impossível de Replicar</p>
                </div>
            </div>
        </footer>
    </div>

    <!-- MODAL DE CONTEÚDO INTEGRAL -->
    <div id="content-modal" class="fixed inset-0 z-[110] hidden items-center justify-center px-6">
        <div class="absolute inset-0 modal-overlay" onclick="closeModal()"></div>
        <div class="relative w-full max-w-lg bg-[#FDFDFD] border border-white rounded-[3rem] p-10 shadow-2xl max-h-[85vh] overflow-y-auto custom-scrollbar text-[#3E2723]">
            <header class="flex items-center justify-between mb-10">
                <div class="flex items-center gap-5">
                    <div id="modal-icon-bg" class="w-10 h-10 rounded-2xl bg-[#3E2723] text-white flex items-center justify-center shadow-lg"></div>
                    <h3 id="modal-title" class="text-[11px] uppercase tracking-[0.3em] font-bold font-serif"></h3>
                </div>
                <button onclick="closeModal()" class="p-2 hover:bg-stone-100 rounded-full transition-colors text-stone-300">
                    <svg xmlns="http://www.w3.org/2000/svg" width="22" height="22" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1" stroke-linecap="round" stroke-linejoin="round"><path d="M18 6 6 18M6 6l12 12"/></svg>
                </button>
            </header>
            <div id="modal-content" class="cv-content font-light text-[#3E2723]/90"></div>
            <button onclick="closeModal()" class="mt-14 w-full py-5 rounded-3xl bg-[#3E2723] text-white text-[10px] uppercase tracking-[0.4em] font-light shadow-xl hover:bg-[#2D1B19] transition-all">
                Regressar
            </button>
        </div>
    </div>

    <!-- MODAL DE COLABORAÇÃO (CTA) -->
    <div id="collab-modal" class="fixed inset-0 z-[120] hidden items-center justify-center px-6">
        <div class="absolute inset-0 bg-[#3E2723]/30 backdrop-blur-2xl" onclick="toggleCollabModal(false)"></div>
        <div class="relative w-full max-w-md bg-white border border-stone-100 rounded-none p-12 shadow-2xl text-[#3E2723]">
            <header class="text-center mb-14">
                <div class="w-14 h-14 rounded-full border border-stone-100 flex items-center justify-center mx-auto mb-6">
                    <svg xmlns="http://www.w3.org/2000/svg" width="24" height="24" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.2" stroke-linecap="round" stroke-linejoin="round" class="text-[#3E2723]"><path d="M6 3h12l4 6-10 13L2 9Z"/><path d="M11 3 8 9l4 13 4-13-3-6"/><path d="M2 9h20"/></svg>
                </div>
                <h3 class="text-[10px] uppercase tracking-[0.6em] font-bold mb-5 font-serif">Colaboração</h3>
                <p class="font-light opacity-50 italic">"Podes copiar os dados de contacto abaixo para iniciarmos a arquitetura do seu projeto."</p>
            </header>

            <div class="space-y-4">
                <button onclick="copyAndFeedback('+351 938 314 308', 'phone-btn')" id="phone-btn" class="w-full py-7 border border-stone-100 flex items-center justify-between px-10 hover:bg-stone-50 transition-all group relative">
                    <div class="flex items-center gap-6">
                        <svg xmlns="http://www.w3.org/2000/svg" width="18" height="18" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.2" stroke-linecap="round" stroke-linejoin="round" class="text-stone-300 group-hover:text-[#3E2723] transition-colors"><path d="M22 16.92v3a2 2 0 0 1-2.18 2 19.79 19.79 0 0 1-8.63-3.07 19.5 19.5 0 0 1-6-6 19.79 19.79 0 0 1-3.07-8.67A2 2 0 0 1 4.11 2h3a2 2 0 0 1 2 1.72 12.84 12.84 0 0 0 .7 2.81 2 2 0 0 1-.45 2.11L8.09 9.91a16 16 0 0 0 6 6l1.27-1.27a2 2 0 0 1 2.11-.45 12.84 12.84 0 0 0 2.81.7A2 2 0 0 1 22 16.92z"/></svg>
                        <div class="text-left">
                            <span class="block font-bold tracking-[0.3em] uppercase" style="font-size: 10px !important;">Ligar / Número</span>
                            <span class="block font-light opacity-40" style="font-size: 10px !important;">+351 938 314 308</span>
                        </div>
                    </div>
                    <div class="icon-swap">
                        <svg xmlns="http://www.w3.org/2000/svg" width="14" height="14" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.2" stroke-linecap="round" stroke-linejoin="round" class="text-stone-200 group-hover:text-stone-400"><rect width="14" height="14" x="8" y="8" rx="2" ry="2"/><path d="M4 16c-1.1 0-2-.9-2-2V4c0-1.1.9-2 2-2h10c1.1 0 2 .9 2 2"/></svg>
                    </div>
                </button>

                <button onclick="copyAndFeedback('aleydafigueira66@gmail.com', 'email-btn')" id="email-btn" class="w-full py-7 border border-stone-100 flex items-center justify-between px-10 hover:bg-stone-50 transition-all group relative">
                    <div class="flex items-center gap-6">
                        <svg xmlns="http://www.w3.org/2000/svg" width="18" height="18" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.2" stroke-linecap="round" stroke-linejoin="round" class="text-stone-300 group-hover:text-[#3E2723] transition-colors"><rect width="20" height="16" x="2" y="4" rx="2"/><path d="m22 7-8.97 5.7a1.94 1.94 0 0 1-2.06 0L2 7"/></svg>
                        <div class="text-left">
                            <span class="block font-bold tracking-[0.3em] uppercase" style="font-size: 10px !important;">E-mail</span>
                            <span class="block font-light opacity-40" style="font-size: 10px !important;">aleydafigueira66@gmail.com</span>
                        </div>
                    </div>
                    <div class="icon-swap">
                        <svg xmlns="http://www.w3.org/2000/svg" width="14" height="14" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.2" stroke-linecap="round" stroke-linejoin="round" class="text-stone-200 group-hover:text-stone-400"><rect width="14" height="14" x="8" y="8" rx="2" ry="2"/><path d="M4 16c-1.1 0-2-.9-2-2V4c0-1.1.9-2 2-2h10c1.1 0 2 .9 2 2"/></svg>
                    </div>
                </button>

                <div class="p-10 bg-[#3E2723]/5 border-l border-[#3E2723] flex flex-col items-center text-center space-y-6">
                    <div class="w-16 h-16 rounded-full bg-white flex items-center justify-center shadow-sm border border-stone-50">
                        <svg xmlns="http://www.w3.org/2000/svg" width="24" height="24" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.2" stroke-linecap="round" stroke-linejoin="round" class="text-[#3E2723]"><path d="M21 15a2 2 0 0 1-2 2H7l-4 4V5a2 2 0 0 1 2-2h14a2 2 0 0 1 2 2z"/></svg>
                    </div>
                    <p class="font-light opacity-80 max-w-[240px]">
                        O número de WhatsApp é o mesmo dedicado a chamadas (+351 938 314 308). Entre em contacto para iniciarmos a nossa parceria.
                    </p>
                </div>
            </div>

            <button onclick="toggleCollabModal(false)" class="mt-12 w-full py-4 text-[9px] uppercase tracking-[0.5em] font-light text-stone-300 hover:text-stone-600 transition-colors border-t border-stone-50">
                Regressar
            </button>
        </div>
    </div>

    <!-- MODAL DE CONTACTO FOOTER -->
    <div id="simple-contact-modal" class="fixed inset-0 z-[130] hidden items-center justify-center px-6">
        <div class="absolute inset-0 bg-[#3E2723]/40 backdrop-blur-md" onclick="hideSimpleContact()"></div>
        <div class="relative bg-[#FDFDFD] border border-white rounded-[2.5rem] p-12 shadow-2xl text-center max-w-sm w-full animate-in fade-in slide-in-from-bottom-5">
            <h4 class="text-[9px] uppercase tracking-[0.6em] text-stone-400 mb-4 font-bold font-serif">Informação</h4>
            <p id="simple-contact-value" class="font-light text-[#3E2723] mb-10 tracking-tight break-all" style="font-size: 16px !important;"></p>
            <div class="flex flex-col gap-4">
                <button id="copy-simple-btn" class="w-full py-5 bg-[#3E2723] text-white rounded-2xl text-[9px] uppercase tracking-[0.4em] flex items-center justify-center gap-4 transition-all font-bold">
                    Copiar Dados
                </button>
                <button onclick="hideSimpleContact()" class="w-full py-5 bg-stone-50 border border-stone-100 rounded-2xl text-[9px] uppercase tracking-[0.4em] text-stone-400 font-bold hover:bg-stone-100 transition-all">
                    Fechar
                </button>
            </div>
        </div>
    </div>

    <script>
        const technologies = ["Hostinger", "Canva", "Gemini", "Copilot", "Grok", "Codepen", "Replit"];
        let currentTechIndex = 0;

        const icons = {
            curriculo: `<svg xmlns="http://www.w3.org/2000/svg" width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.2" stroke-linecap="round" stroke-linejoin="round"><path d="M14 2H6a2 2 0 0 0-2 2v16a2 2 0 0 0 2 2h12a2 2 0 0 0 2-2V8z"/><polyline points="14 2 14 8 20 8"/><line x1="16" y1="13" x2="8" y2="13"/><line x1="16" y1="17" x2="8" y2="17"/><line x1="10" y1="9" x2="8" y2="9"/></svg>`,
            perfil: `<svg xmlns="http://www.w3.org/2000/svg" width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.2" stroke-linecap="round" stroke-linejoin="round"><path d="M19 21v-2a4 4 0 0 0-4-4H9a4 4 0 0 0-4 4v2"/><circle cx="12" cy="7" r="4"/></svg>`,
            atuacao: `<svg xmlns="http://www.w3.org/2000/svg" width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.2" stroke-linecap="round" stroke-linejoin="round"><circle cx="12" cy="12" r="10"/><path d="m16.24 7.76-1.42 5.66-5.66 1.42 1.42-5.66 5.66-1.42Z"/></svg>`,
            tecnologia: `<svg xmlns="http://www.w3.org/2000/svg" width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.2" stroke-linecap="round" stroke-linejoin="round"><rect x="4" y="4" width="16" height="16" rx="2"/><rect x="9" y="9" width="6" height="6"/><path d="M15 2v2"/><path d="M15 20v2"/><path d="M2 15h2"/><path d="M2 9h2"/></svg>`,
            manifesto: `<svg xmlns="http://www.w3.org/2000/svg" width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.2" stroke-linecap="round" stroke-linejoin="round"><path d="M3 21c3 0 7-1 7-8V5c0-1.25-.756-2.017-2-2H4c-1.25 0-2 .75-2 1.972V11c0 3 1 7 8 7m12 3c-3 0-7-1-7-8V5c0-1.25.756-2.017 2-2h4c1.25 0 2 .75 2 1.972V11c0 3-1 7-8 7"/></svg>`
        };

        const sectionData = {
            curriculo: {
                title: "Currículo Profissional — Aleyda Figueira",
                icon: icons.curriculo,
                content: `
                    <div class="space-y-8 font-light">
                        <header class="text-center pb-10 border-b border-stone-50">
                            <p class="font-bold uppercase tracking-[0.2em] font-serif" style="font-size: 15px !important;">Aleyda Figueira</p>
                            <p class="uppercase tracking-widest mt-3 opacity-50" style="font-size: 10px !important;">Designer Autodidata • Criadora Editorial • Diretora Estética</p>
                            <p class="uppercase tracking-widest opacity-30 mt-1" style="font-size: 8px !important;">Fundadora do Ateliê Intelectual Lunara Florence</p>
                        </header>

                        <h4>📌 Perfil Profissional</h4>
                        <p>Sou uma designer autodidata, criadora editorial e diretora estética especializada em construir identidades digitais profundas, proprietárias e impossíveis de replicar. O meu trabalho é orientado para serviços digitais, estratégias e ferramentas que permitem a uma marca criar identidade, dar voz, posicionar-se com clareza e impactar através do seu diferencial real.</p>
                        <p>Acredito que marcas premium e de luxo valorizam aquilo que permanece na mente do cliente: a experiência, o detalhe, a sensação de exclusividade e a narrativa que as acompanha. E é exatamente para isso que existo — e nisto que atuo.</p>
                        <p>Na Lunara Florence, desenvolvo universos visuais completos, estética editorial premium, personagens artificiais exclusivas e narrativas visuais que transformam marcas em presenças memoráveis.</p>

                        <h4>📂 Experiência Profissional</h4>
                        <div class="space-y-5">
                            <p class="font-bold" style="font-size: 13px !important;">Designer & Diretora Criativa — Lunara Florence</p>
                            <p class="opacity-60 italic" style="font-size: 11px !important;">Atuação contínua desde a fundação</p>
                            <p>Responsável por todo o ecossistema visual e intelectual da marca:</p>
                            <ul class="list-disc pl-5 space-y-2">
                                <li>Criação de universos visuais autorais e proprietários</li>
                                <li>Desenvolvimento de personagens artificiais exclusivas</li>
                                <li>Direção estética de coleções, séries editoriais e vitrines digitais</li>
                                <li>Criação de revistas digitais, vitrines e portfólios imersivos</li>
                                <li>Construção de narrativa editorial e institucional</li>
                                <li>Direção da IA como auxiliar técnico do ateliê intelectual</li>
                            </ul>
                            <p class="font-bold mt-4" style="font-size: 11px !important; color: var(--accent);">Resultados Consolidados:</p>
                            <ul class="list-disc pl-5 space-y-2">
                                <li>Mais de 50 imagens autorais para o acervo visual da marca</li>
                                <li>Mais de 50 criativos editoriais com estética premium</li>
                                <li>Consolidação de um ecossistema visual impossível de replicar</li>
                            </ul>
                        </div>

                        <h4>⭐ Diferenciais do Ateliê</h4>
                        <ul class="list-disc pl-5 space-y-2">
                            <li>Ateliê intelectual como origem de toda criação</li>
                            <li>Estética autoral e assinatura visual própria</li>
                            <li>Criação de personagens artificiais exclusivas</li>
                            <li>Domínio de IA como ferramenta estratégica</li>
                            <li>Produção em escala sem perda de qualidade</li>
                            <li>Profundidade conceptual e luxo intelectual</li>
                        </ul>

                        <h4>🎓 Formação & Métodos</h4>
                        <p><strong>Autodidata:</strong> Estudo independente, prática contínua, experimentação criativa e dedicação intelectual profunda.</p>

                        <h4>💬 Soft Skills</h4>
                        <div class="grid grid-cols-2 gap-3 uppercase font-bold tracking-tighter" style="font-size: 9px !important;">
                            <span class="p-3 border border-stone-50 rounded bg-stone-50/30">Comunicação Clara</span>
                            <span class="p-3 border border-stone-50 rounded bg-stone-50/30">Pensamento Estratégico</span>
                            <span class="p-3 border border-stone-50 rounded bg-stone-50/30">Criatividade Aplicada</span>
                            <span class="p-3 border border-stone-50 rounded bg-stone-50/30">Direção Conceptual</span>
                        </div>
                    </div>
                `
            },
            perfil: {
                title: "Perfil & Lema",
                icon: icons.perfil,
                content: `
                    <div class="space-y-8">
                        <p>Sou uma designer autodidata, criadora editorial e diretora estética especializada em construir identidades digitais profundas, proprietárias e impossíveis de replicar.</p>
                        <p>O meu trabalho é orientado para serviços digitais, estratégias e ferramentas que permitem a uma marca criar identidade, dar voz, posicionar-se com clareza e impactar através do seu diferencial real.</p>
                        <div class="p-10 bg-[#3E2723]/5 border-l border-[#3E2723]/20">
                            <h4 class="uppercase tracking-[0.5em] font-bold mb-6 opacity-30 font-serif" style="font-size: 10px !important; border: none; margin: 0; padding: 0;">✨ Lema</h4>
                            <p class="italic leading-relaxed text-base font-light">"O cliente deve escolher-me por ser eu a fazer. Porque cada criação que entrego carrega a minha assinatura, a minha visão e o meu rigor. E é por isso que tudo o que faço cria impacto, diferencia e gera resultados. O sucesso não é consequência do acaso — é consequência da autoria."</p>
                        </div>
                    </div>
                `
            },
            atuacao: {
                title: "Atuação & Design",
                icon: icons.atuacao,
                content: `
                    <div class="space-y-8 max-h-[50vh] overflow-y-auto pr-3 custom-scrollbar">
                        <h4>📱 Redes Sociais</h4>
                        <ul class="list-disc pl-5 space-y-2">
                            <li>Planeamento editorial com narrativa estratégica e estética autoral</li>
                            <li>Criação de criativos premium com linguagem editorial</li>
                            <li>Desenvolvimento de calendários de conteúdo com coerência visual</li>
                            <li>Copywriting institucional e narrativo</li>
                            <li>Gestão de identidade visual e posicionamento digital</li>
                            <li>Campanhas com personagens artificiais exclusivas</li>
                            <li>Publicidade editorial aplicada ao branding</li>
                        </ul>

                        <h4>🎨 Direção Criativa</h4>
                        <ul class="list-disc pl-5 space-y-2">
                            <li>Criação de universos visuais completos</li>
                            <li>Desenvolvimento de estética proprietária e assinatura visual</li>
                            <li>Direção de arte para coleções e vitrines digitais</li>
                            <li>Arquitetura de identidade visual com profundidade conceptual</li>
                            <li>Criação de personagens artificiais como arquétipos</li>
                        </ul>

                        <h4>🖥️ Design Digital</h4>
                        <ul class="list-disc pl-5 space-y-2">
                            <li>Revistas digitais, catálogos e materiais imersivos</li>
                            <li>Desenvolvimento de portfólios com storytelling visual</li>
                            <li>Construção de loadingpages e layouts autorais do zero</li>
                            <li>Organização visual estratégica no Canva</li>
                            <li>Arquitetura de vitrines editoriais para serviços</li>
                        </ul>
                    </div>
                `
            },
            tecnologia: {
                title: "Tecnologia & IA",
                icon: icons.tecnologia,
                content: `
                    <div class="space-y-8">
                        <header class="p-8 bg-[#3E2723]/5 rounded-3xl">
                            <p class="font-medium italic">IA como ferramenta estratégica — Não como substituto da alma criativa.</p>
                        </header>
                        <h4>🤖 Aplicação Técnica</h4>
                        <ul class="list-disc pl-5 space-y-3">
                            <li>Criação de prompts avançados para geração de imagens e conceitos</li>
                            <li>Direção da IA como assistente técnico do ateliê intelectual</li>
                            <li>Desenvolvimento de acervos visuais exclusivos e proprietários</li>
                            <li>Criação de personagens artificiais que representam o universo da marca</li>
                            <li>Integração estratégica da IA sem perda de autoria</li>
                            <li>Construção de estética editorial tecnológica</li>
                        </ul>
                    </div>
                `
            },
            manifesto: {
                title: "O Manifesto Lunara",
                icon: icons.manifesto,
                content: `
                    <div class="space-y-8 font-serif italic text-sm leading-relaxed max-h-[60vh] overflow-y-auto pr-3 custom-scrollbar">
                        <p class="text-base font-bold not-italic border-b border-stone-50 pb-6" style="font-size: 15px !important;">"Essência nobre, conteúdos fascinantes."</p>
                        
                        <p>Acredito que o futuro não é montra, mas obra em construção. Que o futuro se constrói com clareza, detalhe e confiança. E que o que define a identidade de uma marca é a essência que se reflete no detalhe de tudo o que cria.</p>
                        
                        <p>É no detalhe — silencioso, preciso, intencional — que uma marca revela quem é. Não no que mostra, mas no que sustenta. Não no que publica, mas no que constrói.</p>

                        <p>Acredito em marcas que pensam antes de falar. Que criam antes de aparecer. Que estruturam antes de se expor. Marcas que entendem que estética é linguagem. Que narrativa é posicionamento. Que presença é identidade.</p>

                        <p class="text-base font-bold text-[#3E2723] pt-10 not-italic border-t border-stone-50" style="font-size: 15px !important;">O futuro pertence às marcas que tratam cada peça como obra, cada detalhe como assinatura, cada gesto como continuidade, cada criação como legado.</p>

                        <p class="pt-6 opacity-50">É nesse espaço — entre intenção e execução — que nasce o meu trabalho: profundo, autoral, editorial e impossível de replicar.</p>
                    </div>
                `
            }
        };

        window.onload = () => {
            setTimeout(() => {
                document.getElementById('shutter-left').classList.add('shutter-open-left');
                document.getElementById('shutter-right').classList.add('shutter-open-right');
                setTimeout(() => {
                    document.getElementById('loader').style.display = 'none';
                    document.getElementById('welcome-screen').classList.remove('hidden-app');
                    document.getElementById('welcome-screen').classList.add('flex');
                }, 1000);
            }, 2000);
            initTechCarousel();
        };

        function enterApp() {
            document.getElementById('welcome-screen').classList.add('hidden-app');
            document.getElementById('welcome-screen').classList.remove('flex');
            document.getElementById('main-app').classList.remove('hidden-app');
            document.getElementById('main-app').classList.add('fade-in');
        }

        function openModal(id) {
            const data = sectionData[id];
            document.getElementById('modal-title').innerText = data.title;
            document.getElementById('modal-icon-bg').innerHTML = data.icon;
            document.getElementById('modal-content').innerHTML = data.content;
            document.getElementById('content-modal').classList.remove('hidden');
            document.getElementById('content-modal').classList.add('flex');
        }

        function closeModal() {
            document.getElementById('content-modal').classList.add('hidden');
            document.getElementById('content-modal').classList.remove('flex');
        }

        function toggleCollabModal(show) {
            const modal = document.getElementById('collab-modal');
            if(show) {
                modal.classList.remove('hidden');
                modal.classList.add('flex');
            } else {
                modal.classList.add('hidden');
                modal.classList.remove('flex');
            }
        }

        function copyAndFeedback(text, btnId) {
            const el = document.createElement('textarea');
            el.value = text;
            document.body.appendChild(el);
            el.select();
            document.execCommand('copy');
            document.body.removeChild(el);

            const btn = document.getElementById(btnId);
            const originalIcon = btn.querySelector('.icon-swap').innerHTML;
            btn.querySelector('.icon-swap').innerHTML = '<svg xmlns="http://www.w3.org/2000/svg" width="14" height="14" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" class="text-green-600"><path d="M20 6 9 17l-5-5"/></svg>';
            setTimeout(() => { btn.querySelector('.icon-swap').innerHTML = originalIcon; }, 2000);
        }

        function showSimpleContact(type, value) {
            document.getElementById('simple-contact-value').innerText = value;
            document.getElementById('copy-simple-btn').onclick = () => {
                const el = document.createElement('textarea');
                el.value = value;
                document.body.appendChild(el);
                el.select();
                document.execCommand('copy');
                document.body.removeChild(el);
                const btn = document.getElementById('copy-simple-btn');
                btn.innerText = 'Copiado!';
                setTimeout(() => btn.innerText = 'Copiar Dados', 2000);
            };
            document.getElementById('simple-contact-modal').classList.remove('hidden');
            document.getElementById('simple-contact-modal').classList.add('flex');
        }

        function hideSimpleContact() {
            document.getElementById('simple-contact-modal').classList.add('hidden');
            document.getElementById('simple-contact-modal').classList.remove('flex');
        }

        function initTechCarousel() {
            const container = document.getElementById('tech-carousel');
            technologies.forEach((tech, i) => {
                const div = document.createElement('div');
                div.id = `tech-${i}`;
                div.className = `absolute inset-0 flex items-center justify-center transition-all duration-1000 opacity-0 translate-y-8 scale-90 pointer-events-none`;
                div.innerHTML = `<h3 class="shimmer-tech uppercase font-serif text-[#3E2723]" style="font-size: 22px !important;">${tech}</h3>`;
                container.appendChild(div);
            });

            setInterval(() => {
                const prev = document.getElementById(`tech-${currentTechIndex}`);
                if(prev) {
                    prev.classList.add('opacity-0', 'translate-y-8', 'scale-90');
                    prev.classList.remove('opacity-100', 'translate-y-0', 'scale-105');
                }
                currentTechIndex = (currentTechIndex + 1) % technologies.length;
                const next = document.getElementById(`tech-${currentTechIndex}`);
                if(next) {
                    next.classList.remove('opacity-0', 'translate-y-8', 'scale-90');
                    next.classList.add('opacity-100', 'translate-y-0', 'scale-105');
                }
            }, 4000);
            document.getElementById(`tech-0`).classList.remove('opacity-0', 'translate-y-8', 'scale-90');
            document.getElementById(`tech-0`).classList.add('opacity-100', 'translate-y-0', 'scale-105');
        }
    </script>
</body>
</html>

```
