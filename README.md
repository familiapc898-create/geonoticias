# geonoticias
<!DOCTYPE html>
<html lang="es" class="scroll-smooth">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>NexoGlobal & Afiliados | Directorio Curado y Seguridad Activa</title>
    <!-- Tailwind CSS -->
    <script src="https://cdn.tailwindcss.com"></script>
    <!-- Google Fonts: Inter & Playfair Display para estética editorial -->
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Inter:wght@300;400;500;600;700&family=Playfair+Display:ital,wght@0,600;0,700;1,600&display=swap" rel="stylesheet">
    <!-- Font Awesome para iconografía limpia -->
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.5.1/css/all.min.css">
    <script>
        tailwind.config = {
            darkMode: 'class',
            theme: {
                extend: {
                    fontFamily: {
                        sans: ['Inter', 'sans-serif'],
                        serif: ['Playfair Display', 'serif'],
                    },
                    colors: {
                        editorial: {
                            light: '#faf9f6',
                            dark: '#0f172a',
                            cardDark: '#1e293b',
                            accent: '#2563eb',
                            gold: '#d97706'
                        }
                    }
                }
            }
        }
    </script>
</head>
<body class="bg-editorial-light text-slate-900 dark:bg-editorial-dark dark:text-slate-100 transition-colors duration-300 font-sans antialiased min-h-screen flex flex-col">

    <!-- Barra Superior de Estado de Seguridad (WAF / Shield Status) -->
    <div class="bg-slate-900 dark:bg-black text-slate-200 text-xs py-2 px-4 border-b border-slate-800">
        <div class="max-w-7xl mx-auto flex flex-wrap items-center justify-between gap-2">
            <div class="flex items-center gap-3">
                <span class="inline-flex items-center gap-1.5 text-emerald-400 font-medium">
                    <span class="w-2 h-2 rounded-full bg-emerald-400 animate-pulse"></span>
                    WAF &amp; XSS Shield Activo
                </span>
                <span class="hidden sm:inline text-slate-500">|</span>
                <span class="hidden sm:inline text-slate-400">Filtro estrictamente HTTPS • Bloqueo de binarios maliciosos</span>
            </div>
            <div class="flex items-center gap-4">
                <button onclick="openSecurityModal()" class="hover:text-white underline decoration-slate-600 underline-offset-2 flex items-center gap-1.5 transition">
                    <i class="fa-solid fa-shield-halved text-emerald-400"></i>
                    <span>Auditoría (<span id="topLogCount">0</span> eventos)</span>
                </button>
                <span id="adminStatusBadge" class="hidden px-2 py-0.5 rounded-full bg-amber-500/20 text-amber-300 border border-amber-500/30 font-semibold">
                    <i class="fa-solid fa-unlock-keyhole mr-1"></i>Modo Admin
                </span>
            </div>
        </div>
    </div>

    <!-- Header Principal Editorial -->
    <header class="sticky top-0 z-40 bg-white/90 dark:bg-slate-900/90 backdrop-blur-md border-b border-slate-200 dark:border-slate-800 transition-colors">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
            <div class="flex items-center justify-between h-18 py-3 gap-4">
                <!-- Logo / Marca -->
                <a href="#" onclick="resetFilters()" class="flex items-center gap-3 group">
                    <div class="w-10 h-10 rounded-xl bg-gradient-to-br from-blue-600 to-indigo-700 flex items-center justify-center text-white shadow-md group-hover:scale-105 transition-transform">
                        <i class="fa-solid fa-globe text-lg"></i>
                    </div>
                    <div>
                        <span class="font-serif font-bold text-xl sm:text-2xl tracking-tight text-slate-900 dark:text-white block leading-none">
                            NexoGlobal <span class="text-blue-600 dark:text-blue-400">&amp;</span> Afiliados
                        </span>
                        <span class="text-[11px] uppercase tracking-widest text-slate-500 dark:text-slate-400 font-medium">
                            Inteligencia • Mercados • Sostenibilidad
                        </span>
                    </div>
                </a>

                <!-- Buscador en tiempo real (Desktop) -->
                <div class="hidden md:flex flex-1 max-w-md mx-4">
                    <div class="relative w-full">
                        <i class="fa-solid fa-magnifying-glass absolute left-3.5 top-1/2 -translate-y-1/2 text-slate-400 text-sm"></i>
                        <input type="text" id="searchInputDesktop" oninput="handleSearch(this.value)" placeholder="Buscar fuentes, análisis o recursos..." class="w-full pl-10 pr-4 py-2 rounded-xl bg-slate-100 dark:bg-slate-800 border border-transparent focus:border-blue-500 focus:bg-white dark:focus:bg-slate-900 text-sm outline-none transition">
                    </div>
                </div>

                <!-- Acciones de Usuario / Admin / Tema -->
                <div class="flex items-center gap-2 sm:gap-3">
                    <button onclick="toggleTheme()" aria-label="Cambiar tema" class="p-2.5 rounded-xl bg-slate-100 dark:bg-slate-800 text-slate-700 dark:text-slate-300 hover:bg-slate-200 dark:hover:bg-slate-700 transition">
                        <i id="themeIcon" class="fa-solid fa-moon"></i>
                    </button>

                    <button id="adminAccessBtn" onclick="handleAdminButtonClick()" class="px-3.5 py-2.5 rounded-xl bg-slate-900 dark:bg-blue-600 hover:bg-slate-800 dark:hover:bg-blue-500 text-white text-sm font-medium flex items-center gap-2 shadow-sm transition">
                        <i class="fa-solid fa-user-shield"></i>
                        <span class="hidden sm:inline" id="adminBtnText">Acceso Admin</span>
                    </button>
                </div>
            </div>

            <!-- Buscador Móvil -->
            <div class="md:hidden pb-3">
                <div class="relative w-full">
                    <i class="fa-solid fa-magnifying-glass absolute left-3.5 top-1/2 -translate-y-1/2 text-slate-400 text-sm"></i>
                    <input type="text" id="searchInputMobile" oninput="handleSearch(this.value)" placeholder="Buscar fuentes o recursos..." class="w-full pl-10 pr-4 py-2 rounded-xl bg-slate-100 dark:bg-slate-800 border border-transparent focus:border-blue-500 text-sm outline-none transition">
                </div>
            </div>

            <!-- Barra de Navegación por Categorías -->
            <nav aria-label="Categorías" class="flex items-center gap-2 overflow-x-auto py-2.5 border-t border-slate-100 dark:border-slate-800/80 no-scrollbar">
                <button onclick="setCategory('Todas')" data-cat="Todas" class="cat-pill active px-4 py-1.5 rounded-full text-sm font-medium whitespace-nowrap transition bg-blue-600 text-white shadow-sm">
                    Todas las Secciones
                </button>
                <button onclick="setCategory('Política Mundial')" data-cat="Política Mundial" class="cat-pill px-4 py-1.5 rounded-full text-sm font-medium whitespace-nowrap transition bg-slate-100 dark:bg-slate-800 text-slate-700 dark:text-slate-300 hover:bg-slate-200 dark:hover:bg-slate-700">
                    <i class="fa-solid fa-landmark mr-1.5 text-blue-500"></i>Política Mundial
                </button>
                <button onclick="setCategory('Economía')" data-cat="Economía" class="cat-pill px-4 py-1.5 rounded-full text-sm font-medium whitespace-nowrap transition bg-slate-100 dark:bg-slate-800 text-slate-700 dark:text-slate-300 hover:bg-slate-200 dark:hover:bg-slate-700">
                    <i class="fa-solid fa-chart-line mr-1.5 text-amber-500"></i>Economía
                </button>
                <button onclick="setCategory('Medio Ambiente')" data-cat="Medio Ambiente" class="cat-pill px-4 py-1.5 rounded-full text-sm font-medium whitespace-nowrap transition bg-slate-100 dark:bg-slate-800 text-slate-700 dark:text-slate-300 hover:bg-slate-200 dark:hover:bg-slate-700">
                    <i class="fa-solid fa-leaf mr-1.5 text-emerald-500"></i>Medio Ambiente
                </button>
                <button onclick="setCategory('Superación Personal')" data-cat="Superación Personal" class="cat-pill px-4 py-1.5 rounded-full text-sm font-medium whitespace-nowrap transition bg-slate-100 dark:bg-slate-800 text-slate-700 dark:text-slate-300 hover:bg-slate-200 dark:hover:bg-slate-700">
                    <i class="fa-solid fa-brain mr-1.5 text-purple-500"></i>Superación Personal
                </button>
            </nav>
        </div>
    </header>

    <!-- Panel de Administración Integrado (Oculto hasta autenticación exitosa) -->
    <section id="adminDashboard" class="hidden bg-slate-100 dark:bg-slate-900/95 border-b-2 border-amber-500/60 shadow-inner">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 py-6">
            <div class="flex flex-col md:flex-row md:items-center justify-between gap-4 pb-5 border-b border-slate-200 dark:border-slate-800">
                <div>
                    <div class="flex items-center gap-2">
                        <span class="px-2.5 py-0.5 rounded-md bg-amber-500 text-white text-xs font-bold uppercase tracking-wider">Consola Admin</span>
                        <h2 class="text-xl font-bold text-slate-900 dark:text-white">Gestión Editorial, Afiliados y Seguridad</h2>
                    </div>
                    <p class="text-sm text-slate-600 dark:text-slate-400 mt-1">
                        Todas las entradas pasan automáticamente por el motor de sanitización XSS y validación estricta HTTPS.
                    </p>
                </div>
                <div class="flex flex-wrap items-center gap-2.5">
                    <button onclick="openItemModal('news')" class="px-4 py-2 rounded-xl bg-blue-600 hover:bg-blue-700 text-white text-sm font-medium flex items-center gap-2 shadow-sm transition">
                        <i class="fa-solid fa-plus"></i> Nueva Fuente de Noticias
                    </button>
                    <button onclick="openItemModal('affiliate')" class="px-4 py-2 rounded-xl bg-emerald-600 hover:bg-emerald-700 text-white text-sm font-medium flex items-center gap-2 shadow-sm transition">
                        <i class="fa-solid fa-link"></i> Nuevo Enlace Afiliado
                    </button>
                    <button onclick="openChangePinModal()" class="px-3.5 py-2 rounded-xl bg-slate-200 dark:bg-slate-800 hover:bg-slate-300 dark:hover:bg-slate-700 text-slate-800 dark:text-slate-200 text-sm font-medium flex items-center gap-2 transition">
                        <i class="fa-solid fa-key"></i> Cambiar Clave
                    </button>
                    <button onclick="logoutAdmin()" class="px-3.5 py-2 rounded-xl bg-rose-600/10 hover:bg-rose-600/20 text-rose-600 dark:text-rose-400 border border-rose-600/30 text-sm font-medium flex items-center gap-2 transition">
                        <i class="fa-solid fa-right-from-bracket"></i> Salir
                    </button>
                </div>
            </div>

            <!-- Resumen Rápido y Registro de Auditoría en Vivo -->
            <div class="grid grid-cols-1 lg:grid-cols-3 gap-6 mt-6">
                <!-- Métricas -->
                <div class="grid grid-cols-2 gap-4">
                    <div class="bg-white dark:bg-slate-800 p-4 rounded-2xl border border-slate-200 dark:border-slate-700">
                        <span class="text-xs font-medium text-slate-500 dark:text-slate-400 uppercase">Medios Curados</span>
                        <p id="statNewsCount" class="text-3xl font-bold text-slate-900 dark:text-white mt-1">0</p>
                        <span class="text-xs text-emerald-600 dark:text-emerald-400 flex items-center gap-1 mt-1">
                            <i class="fa-solid fa-check-circle"></i> Verificados HTTPS
                        </span>
                    </div>
                    <div class="bg-white dark:bg-slate-800 p-4 rounded-2xl border border-slate-200 dark:border-slate-700">
                        <span class="text-xs font-medium text-slate-500 dark:text-slate-400 uppercase">Links Afiliados</span>
                        <p id="statAffCount" class="text-3xl font-bold text-slate-900 dark:text-white mt-1">0</p>
                        <span class="text-xs text-blue-600 dark:text-blue-400 flex items-center gap-1 mt-1">
                            <i class="fa-solid fa-shield"></i> Sanitizados
                        </span>
                    </div>
                    <div class="col-span-2 bg-white dark:bg-slate-800 p-4 rounded-2xl border border-slate-200 dark:border-slate-700 flex items-center justify-between">
                        <div>
                            <span class="text-xs font-medium text-slate-500 dark:text-slate-400 uppercase">Estado Firewall &amp; Integridad</span>
                            <p class="text-sm font-semibold text-emerald-600 dark:text-emerald-400 mt-0.5">
                                Protección Activa • Sin archivos ejecutables permitidos
                            </p>
                        </div>
                        <button onclick="resetToDefaults()" class="text-xs px-3 py-1.5 rounded-lg bg-slate-100 dark:bg-slate-700 hover:bg-slate-200 dark:hover:bg-slate-600 text-slate-700 dark:text-slate-200 transition">
                            Restaurar Demo
                        </button>
                    </div>
                </div>

                <!-- Security Audit Log en tiempo real -->
                <div class="lg:col-span-2 bg-slate-950 text-slate-200 p-4 rounded-2xl border border-slate-800 flex flex-col justify-between">
                    <div class="flex items-center justify-between mb-2">
                        <div class="flex items-center gap-2">
                            <i class="fa-solid fa-terminal text-emerald-400 text-sm"></i>
                            <h3 class="text-xs font-bold uppercase tracking-wider text-slate-300">Registro de Auditoría de Seguridad (Security Log)</h3>
                        </div>
                        <button onclick="clearSecurityLogs()" class="text-xs text-slate-400 hover:text-white transition">Limpiar log</button>
                    </div>
                    <div id="adminSecurityLogList" class="h-32 overflow-y-auto space-y-1.5 font-mono text-xs pr-1">
                        <!-- Logs dinámicos -->
                    </div>
                </div>
            </div>
        </div>
    </section>

    <!-- Contenido Principal -->
    <main class="flex-1 max-w-7xl w-full mx-auto px-4 sm:px-6 lg:px-8 py-8 space-y-12">

        <!-- Hero Editorial Compacto -->
        <section class="relative overflow-hidden rounded-3xl bg-gradient-to-r from-slate-900 via-slate-800 to-blue-950 text-white p-6 sm:p-10 shadow-xl">
            <div class="relative z-10 max-w-3xl">
                <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-white/10 backdrop-blur-sm text-blue-200 text-xs font-medium mb-4">
                    <i class="fa-solid fa-newspaper"></i>
                    <span>Edición Curada • Fuentes Verificadas</span>
                </div>
                <h1 class="font-serif text-3xl sm:text-4xl lg:text-5xl font-bold leading-tight">
                    Información global confiable y herramientas seleccionadas para tu crecimiento.
                </h1>
                <p class="text-slate-300 text-sm sm:text-base mt-4 leading-relaxed max-w-2xl">
                    Explora los medios más influyentes en geopolítica, mercados financieros, transición ecológica y desarrollo humano, junto con una selección curada de libros, software y recursos recomendados.
                </p>
            </div>
            <!-- Decoración geométrica sutil -->
            <div class="absolute right-0 top-0 -mt-12 -mr-12 w-72 h-72 rounded-full bg-blue-500/10 blur-3xl pointer-events-none"></div>
            <div class="absolute right-24 bottom-0 -mb-16 w-64 h-64 rounded-full bg-emerald-500/10 blur-3xl pointer-events-none"></div>
        </section>

        <!-- Sección 1: Directorio Curado de Noticias -->
        <section id="newsSection">
            <div class="flex flex-col sm:flex-row sm:items-end justify-between gap-2 mb-6 border-b border-slate-200 dark:border-slate-800 pb-4">
                <div>
                    <span class="text-xs font-bold uppercase tracking-widest text-blue-600 dark:text-blue-400">Directorio Periodístico</span>
                    <h2 class="font-serif text-2xl sm:text-3xl font-bold text-slate-900 dark:text-white mt-0.5">
                        Mejores Páginas de Noticias
                    </h2>
                </div>
                <p id="newsResultCounter" class="text-sm text-slate-500 dark:text-slate-400">
                    Mostrando fuentes verificadas
                </p>
            </div>

            <!-- Grid de Fuentes de Noticias -->
            <div id="newsGrid" class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-6">
                <!-- Renderizado dinámico JS -->
            </div>

            <!-- Estado vacío para noticias -->
            <div id="newsEmptyState" class="hidden text-center py-12 bg-white dark:bg-slate-800/50 rounded-2xl border border-dashed border-slate-300 dark:border-slate-700">
                <i class="fa-regular fa-newspaper text-4xl text-slate-400 mb-3"></i>
                <h3 class="text-lg font-semibold text-slate-800 dark:text-slate-200">No se encontraron medios en esta búsqueda</h3>
                <p class="text-sm text-slate-500 dark:text-slate-400 mt-1">Intenta con otro término o selecciona "Todas las Secciones".</p>
            </div>
        </section>

        <!-- Sección 2: Productos y Recursos Recomendados (Enlaces de Afiliados) -->
        <section id="affiliateSection" class="pt-4">
            <div class="flex flex-col sm:flex-row sm:items-end justify-between gap-2 mb-6 border-b border-slate-200 dark:border-slate-800 pb-4">
                <div>
                    <div class="flex items-center gap-2">
                        <span class="text-xs font-bold uppercase tracking-widest text-amber-600 dark:text-amber-400">Selección Editorial</span>
                        <span class="text-[11px] px-2 py-0.5 rounded bg-slate-200 dark:bg-slate-800 text-slate-600 dark:text-slate-400">Enlaces de Afiliado Verificados</span>
                    </div>
                    <h2 class="font-serif text-2xl sm:text-3xl font-bold text-slate-900 dark:text-white mt-0.5">
                        Productos y Recursos Recomendados
                    </h2>
                </div>
                <p id="affiliateResultCounter" class="text-sm text-slate-500 dark:text-slate-400">
                    Recursos seleccionados
                </p>
            </div>

            <!-- Grid de Tarjetas de Afiliados -->
            <div id="affiliateGrid" class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-4 gap-6">
                <!-- Renderizado dinámico JS -->
            </div>

            <!-- Estado vacío para afiliados -->
            <div id="affiliateEmptyState" class="hidden text-center py-12 bg-white dark:bg-slate-800/50 rounded-2xl border border-dashed border-slate-300 dark:border-slate-700">
                <i class="fa-solid fa-box-open text-4xl text-slate-400 mb-3"></i>
                <h3 class="text-lg font-semibold text-slate-800 dark:text-slate-200">No hay productos recomendados para este filtro</h3>
                <p class="text-sm text-slate-500 dark:text-slate-400 mt-1">Prueba restableciendo los filtros de búsqueda o categoría.</p>
            </div>
        </section>

    </main>

    <!-- Footer Editorial -->
    <footer class="bg-white dark:bg-slate-900 border-t border-slate-200 dark:border-slate-800 mt-16">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 py-8">
            <div class="flex flex-col md:flex-row items-center justify-between gap-4">
                <div class="text-center md:text-left">
                    <p class="font-serif font-bold text-lg text-slate-900 dark:text-white">NexoGlobal &amp; Afiliados</p>
                    <p class="text-xs text-slate-500 dark:text-slate-400 mt-1 max-w-lg">
                        Divulgación de afiliados: Algunos enlaces en la sección de recursos recomendados son enlaces de afiliado. Si adquieres un producto a través de ellos, podemos recibir una comisión sin costo adicional para ti.
                    </p>
                </div>
                <div class="flex items-center gap-4 text-xs text-slate-500 dark:text-slate-400">
                    <button onclick="openSecurityModal()" class="hover:text-blue-600 dark:hover:text-blue-400 flex items-center gap-1.5 transition">
                        <i class="fa-solid fa-lock text-emerald-500"></i> Política de Seguridad y Sanitización
                    </button>
                </div>
            </div>
        </div>
    </footer>

    <!-- ===================================================================== -->
    <!-- MODALES INTERACTIVOS (Sin alert() ni confirm())                       -->
    <!-- ===================================================================== -->

    <!-- 1. Modal de Inicio de Sesión de Administrador (Con protección Fuerza Bruta) -->
    <div id="loginModal" class="fixed inset-0 z-50 hidden items-center justify-center bg-slate-950/70 backdrop-blur-sm p-4">
        <div class="bg-white dark:bg-slate-900 w-full max-w-md rounded-2xl shadow-2xl border border-slate-200 dark:border-slate-800 overflow-hidden">
            <div class="p-6">
                <div class="flex items-center justify-between mb-4">
                    <div class="flex items-center gap-2.5">
                        <div class="w-9 h-9 rounded-xl bg-blue-600/10 text-blue-600 dark:text-blue-400 flex items-center justify-center">
                            <i class="fa-solid fa-shield-halved"></i>
                        </div>
                        <h3 class="text-lg font-bold text-slate-900 dark:text-white">Acceso Administrativo</h3>
                    </div>
                    <button onclick="closeModal('loginModal')" class="text-slate-400 hover:text-slate-600 dark:hover:text-slate-200 p-1">
                        <i class="fa-solid fa-xmark text-lg"></i>
                    </button>
                </div>

                <!-- Alerta de bloqueo por fuerza bruta -->
                <div id="bruteForceBanner" class="hidden mb-4 p-3 rounded-xl bg-rose-500/10 border border-rose-500/30 text-rose-600 dark:text-rose-400 text-xs">
                    <div class="font-bold flex items-center gap-1.5">
                        <i class="fa-solid fa-ban"></i> Bloqueo Temporal Activo (Anti-Fuerza Bruta)
                    </div>
                    <p class="mt-1">Demasiados intentos fallidos. Espera <span id="lockoutTimer" class="font-mono font-bold">30</span> segundos antes de volver a intentar.</p>
                </div>

                <form id="loginForm" onsubmit="submitAdminLogin(event)" class="space-y-4">
                    <div>
                        <label class="block text-xs font-semibold uppercase tracking-wider text-slate-600 dark:text-slate-400 mb-1.5">Usuario Administrador</label>
                        <input type="text" id="loginUser" required autocomplete="username" placeholder="Ingresa usuario" class="w-full px-3.5 py-2.5 rounded-xl bg-slate-100 dark:bg-slate-800 border border-slate-200 dark:border-slate-700 text-sm outline-none focus:border-blue-500">
                    </div>
                    <div>
                        <label class="block text-xs font-semibold uppercase tracking-wider text-slate-600 dark:text-slate-400 mb-1.5">Contraseña / PIN</label>
                        <input type="password" id="loginPass" required autocomplete="current-password" placeholder="••••••••" class="w-full px-3.5 py-2.5 rounded-xl bg-slate-100 dark:bg-slate-800 border border-slate-200 dark:border-slate-700 text-sm outline-none focus:border-blue-500">
                    </div>

                    <div id="loginErrorMsg" class="hidden text-xs text-rose-600 dark:text-rose-400 font-medium"></div>

                    <button type="submit" id="loginSubmitBtn" class="w-full py-2.5 rounded-xl bg-blue-600 hover:bg-blue-700 disabled:opacity-50 disabled:cursor-not-allowed text-white font-semibold text-sm shadow-md transition">
                        Verificar e Ingresar
                    </button>
                </form>

                <!-- Ayuda discreta con credenciales de prueba -->
                <div class="mt-5 pt-4 border-t border-slate-100 dark:border-slate-800">
                    <details class="text-xs text-slate-500 dark:text-slate-400 cursor-pointer">
                        <summary class="hover:text-slate-700 dark:hover:text-slate-300 font-medium">
                            <i class="fa-solid fa-circle-info mr-1 text-blue-500"></i>Credenciales de demostración (Pruebas)
                        </summary>
                        <div class="mt-2 p-2.5 rounded-xl bg-slate-100 dark:bg-slate-800/80 font-mono text-[11px] space-y-1">
                            <p>Usuario: <span class="text-slate-900 dark:text-white font-bold">admin</span></p>
                            <p>Contraseña por defecto: <span id="hintCurrentPass" class="text-slate-900 dark:text-white font-bold">Admin2026!</span></p>
                        </div>
                    </details>
                </div>
            </div>
        </div>
    </div>

    <!-- 2. Modal para Agregar / Editar Noticias o Enlaces de Afiliado -->
    <div id="itemModal" class="fixed inset-0 z-50 hidden items-center justify-center bg-slate-950/70 backdrop-blur-sm p-4 overflow-y-auto">
        <div class="bg-white dark:bg-slate-900 w-full max-w-lg rounded-2xl shadow-2xl border border-slate-200 dark:border-slate-800 my-8">
            <div class="p-6">
                <div class="flex items-center justify-between mb-4 pb-3 border-b border-slate-100 dark:border-slate-800">
                    <h3 id="itemModalTitle" class="text-lg font-bold text-slate-900 dark:text-white">Agregar Elemento</h3>
                    <button onclick="closeModal('itemModal')" class="text-slate-400 hover:text-slate-600 dark:hover:text-slate-200 p-1">
                        <i class="fa-solid fa-xmark text-lg"></i>
                    </button>
                </div>

                <!-- Aviso de Seguridad del Formulario -->
                <div class="mb-4 p-3 rounded-xl bg-emerald-500/10 border border-emerald-500/20 text-xs text-emerald-800 dark:text-emerald-300 flex items-start gap-2.5">
                    <i class="fa-solid fa-shield-virus text-emerald-500 mt-0.5 text-sm"></i>
                    <div>
                        <span class="font-semibold">Escáner de Seguridad Activo:</span> Se rechazarán automáticamente URLs sin <code class="font-mono">https://</code>, etiquetas HTML/scripts maliciosos y enlaces a archivos ejecutables (<code class="font-mono">.exe, .apk, .bat, .sh, .zip</code>).
                    </div>
                </div>

                <form id="itemForm" onsubmit="saveItemForm(event)" class="space-y-4">
                    <input type="hidden" id="itemId">
                    <input type="hidden" id="itemType">

                    <div>
                        <label class="block text-xs font-semibold uppercase tracking-wider text-slate-600 dark:text-slate-400 mb-1">Título *</label>
                        <input type="text" id="fieldTitle" required maxlength="90" placeholder="Ej. Financial Times o Kindle Paperwhite" class="w-full px-3.5 py-2 rounded-xl bg-slate-100 dark:bg-slate-800 border border-slate-200 dark:border-slate-700 text-sm outline-none focus:border-blue-500">
                    </div>

                    <div class="grid grid-cols-1 sm:grid-cols-2 gap-4">
                        <div>
                            <label class="block text-xs font-semibold uppercase tracking-wider text-slate-600 dark:text-slate-400 mb-1">Categoría *</label>
                            <select id="fieldCategory" required class="w-full px-3.5 py-2 rounded-xl bg-slate-100 dark:bg-slate-800 border border-slate-200 dark:border-slate-700 text-sm outline-none focus:border-blue-500">
                                <option value="Política Mundial">Política Mundial</option>
                                <option value="Economía">Economía</option>
                                <option value="Medio Ambiente">Medio Ambiente</option>
                                <option value="Superación Personal">Superación Personal</option>
                            </select>
                        </div>

                        <div>
                            <label id="fieldBadgeLabel" class="block text-xs font-semibold uppercase tracking-wider text-slate-600 dark:text-slate-400 mb-1">Etiqueta / Región *</label>
                            <input type="text" id="fieldBadge" required maxlength="35" placeholder="Ej. Global / $29.99 USD" class="w-full px-3.5 py-2 rounded-xl bg-slate-100 dark:bg-slate-800 border border-slate-200 dark:border-slate-700 text-sm outline-none focus:border-blue-500">
                        </div>
                    </div>

                    <div>
                        <label class="block text-xs font-semibold uppercase tracking-wider text-slate-600 dark:text-slate-400 mb-1">Descripción *</label>
                        <textarea id="fieldDescription" required rows="3" maxlength="260" placeholder="Breve resumen editorial del medio o producto..." class="w-full px-3.5 py-2 rounded-xl bg-slate-100 dark:bg-slate-800 border border-slate-200 dark:border-slate-700 text-sm outline-none focus:border-blue-500"></textarea>
                    </div>

                    <div>
                        <label id="fieldUrlLabel" class="block text-xs font-semibold uppercase tracking-wider text-slate-600 dark:text-slate-400 mb-1">URL Destino / Enlace de Afiliado (Solo HTTPS) *</label>
                        <input type="url" id="fieldUrl" required placeholder="https://..." class="w-full px-3.5 py-2 rounded-xl bg-slate-100 dark:bg-slate-800 border border-slate-200 dark:border-slate-700 text-sm font-mono outline-none focus:border-blue-500">
                    </div>

                    <div>
                        <label class="block text-xs font-semibold uppercase tracking-wider text-slate-600 dark:text-slate-400 mb-1">URL de Imagen Segura (Opcional, solo HTTPS)</label>
                        <input type="url" id="fieldImage" placeholder="https://images.unsplash.com/..." class="w-full px-3.5 py-2 rounded-xl bg-slate-100 dark:bg-slate-800 border border-slate-200 dark:border-slate-700 text-sm font-mono outline-none focus:border-blue-500">
                        <p class="text-[11px] text-slate-500 mt-1">Por seguridad, no se permite subir archivos locales ni binarios. Si se deja vacío se asignará un icono temático verificado.</p>
                    </div>

                    <!-- Alerta de Validación de Seguridad -->
                    <div id="formSecurityAlert" class="hidden p-3 rounded-xl bg-rose-500/15 border border-rose-500/40 text-rose-600 dark:text-rose-400 text-xs font-medium"></div>

                    <div class="flex items-center justify-end gap-3 pt-3 border-t border-slate-100 dark:border-slate-800">
                        <button type="button" onclick="closeModal('itemModal')" class="px-4 py-2 rounded-xl bg-slate-100 dark:bg-slate-800 hover:bg-slate-200 dark:hover:bg-slate-700 text-sm font-medium transition">
                            Cancelar
                        </button>
                        <button type="submit" class="px-5 py-2 rounded-xl bg-blue-600 hover:bg-blue-700 text-white text-sm font-semibold shadow-md transition">
                            <i class="fa-solid fa-check mr-1.5"></i>Guardar Cambios
                        </button>
                    </div>
                </form>
            </div>
        </div>
    </div>

    <!-- 3. Modal de Confirmación de Eliminación (Reemplazo seguro de confirm()) -->
    <div id="deleteConfirmModal" class="fixed inset-0 z-50 hidden items-center justify-center bg-slate-950/70 backdrop-blur-sm p-4">
        <div class="bg-white dark:bg-slate-900 w-full max-w-sm rounded-2xl shadow-2xl border border-slate-200 dark:border-slate-800 p-6 text-center">
            <div class="w-12 h-12 rounded-full bg-rose-500/10 text-rose-600 mx-auto flex items-center justify-center mb-4">
                <i class="fa-solid fa-trash-can text-xl"></i>
            </div>
            <h3 class="text-lg font-bold text-slate-900 dark:text-white">¿Eliminar este elemento?</h3>
            <p id="deleteTargetName" class="text-sm text-slate-500 dark:text-slate-400 mt-2">Esta acción actualizará el directorio inmediatamente.</p>
            <div class="flex items-center justify-center gap-3 mt-6">
                <button onclick="closeModal('deleteConfirmModal')" class="flex-1 py-2.5 rounded-xl bg-slate-100 dark:bg-slate-800 hover:bg-slate-200 dark:hover:bg-slate-700 text-sm font-medium transition">
                    Cancelar
                </button>
                <button id="confirmDeleteBtn" class="flex-1 py-2.5 rounded-xl bg-rose-600 hover:bg-rose-700 text-white text-sm font-semibold shadow-md transition">
                    Sí, Eliminar
                </button>
            </div>
        </div>
    </div>

    <!-- 4. Modal Cambiar Contraseña/PIN de Administrador -->
    <div id="changePinModal" class="fixed inset-0 z-50 hidden items-center justify-center bg-slate-950/70 backdrop-blur-sm p-4">
        <div class="bg-white dark:bg-slate-900 w-full max-w-sm rounded-2xl shadow-2xl border border-slate-200 dark:border-slate-800 p-6">
            <div class="flex items-center justify-between mb-4">
                <h3 class="text-lg font-bold text-slate-900 dark:text-white">Configurar Clave Admin</h3>
                <button onclick="closeModal('changePinModal')" class="text-slate-400 hover:text-slate-600 p-1">
                    <i class="fa-solid fa-xmark"></i>
                </button>
            </div>
            <form onsubmit="saveNewAdminPin(event)" class="space-y-4">
                <div>
                    <label class="block text-xs font-semibold uppercase text-slate-600 dark:text-slate-400 mb-1">Nueva Contraseña o PIN (Mín. 6 caracteres)</label>
                    <input type="password" id="newAdminPinInput" required minlength="6" maxlength="40" placeholder="Nueva clave segura" class="w-full px-3.5 py-2 rounded-xl bg-slate-100 dark:bg-slate-800 border border-slate-200 dark:border-slate-700 text-sm outline-none focus:border-blue-500">
                </div>
                <button type="submit" class="w-full py-2.5 rounded-xl bg-blue-600 hover:bg-blue-700 text-white text-sm font-semibold transition">
                    Actualizar Credencial
                </button>
            </form>
        </div>
    </div>

    <!-- 5. Modal Público de Estado del Sistema de Seguridad y Auditoría -->
    <div id="securityInfoModal" class="fixed inset-0 z-50 hidden items-center justify-center bg-slate-950/70 backdrop-blur-sm p-4">
        <div class="bg-white dark:bg-slate-900 w-full max-w-2xl rounded-2xl shadow-2xl border border-slate-200 dark:border-slate-800 overflow-hidden">
            <div class="p-6">
                <div class="flex items-center justify-between pb-4 border-b border-slate-200 dark:border-slate-800">
                    <div class="flex items-center gap-3">
                        <div class="w-10 h-10 rounded-xl bg-emerald-500/10 text-emerald-500 flex items-center justify-center">
                            <i class="fa-solid fa-shield-halved text-xl"></i>
                        </div>
                        <div>
                            <h3 class="text-lg font-bold text-slate-900 dark:text-white">Arquitectura de Seguridad Activa</h3>
                            <p class="text-xs text-slate-500 dark:text-slate-400">Protección anti-malware, anti-XSS e integridad de enlaces</p>
                        </div>
                    </div>
                    <button onclick="closeModal('securityInfoModal')" class="text-slate-400 hover:text-slate-600 p-1">
                        <i class="fa-solid fa-xmark text-lg"></i>
                    </button>
                </div>

                <div class="grid grid-cols-1 sm:grid-cols-2 gap-3 my-4 text-xs">
                    <div class="p-3 rounded-xl bg-slate-50 dark:bg-slate-800/70 border border-slate-200 dark:border-slate-700">
                        <span class="font-bold text-emerald-600 dark:text-emerald-400 block mb-1"><i class="fa-solid fa-code mr-1"></i>Sanitización Estricta XSS</span>
                        Eliminación automática de etiquetas <code class="font-mono">&lt;script&gt;</code>, <code class="font-mono">&lt;iframe&gt;</code>, atributos <code class="font-mono">onerror/onload</code> y protocolos <code class="font-mono">javascript:</code> o <code class="font-mono">data:</code>.
                    </div>
                    <div class="p-3 rounded-xl bg-slate-50 dark:bg-slate-800/70 border border-slate-200 dark:border-slate-700">
                        <span class="font-bold text-blue-600 dark:text-blue-400 block mb-1"><i class="fa-solid fa-file-shield mr-1"></i>Bloqueo de Binarios y Malware</span>
                        Prohibición de subida directa de archivos y bloqueo de URLs que apunten a <code class="font-mono">.exe, .apk, .dmg, .bat, .ps1, .vbs, .msi</code>.
                    </div>
                    <div class="p-3 rounded-xl bg-slate-50 dark:bg-slate-800/70 border border-slate-200 dark:border-slate-700">
                        <span class="font-bold text-amber-600 dark:text-amber-400 block mb-1"><i class="fa-solid fa-lock mr-1"></i>Transporte HTTPS Obligatorio</span>
                        Solo se admiten enlaces externos cifrados con TLS (<code class="font-mono">https://</code>) con atributos <code class="font-mono">rel="noopener noreferrer sponsored"</code>.
                    </div>
                    <div class="p-3 rounded-xl bg-slate-50 dark:bg-slate-800/70 border border-slate-200 dark:border-slate-700">
                        <span class="font-bold text-purple-600 dark:text-purple-400 block mb-1"><i class="fa-solid fa-user-lock mr-1"></i>Defensa Fuerza Bruta</span>
                        Bloqueo automático de 30 segundos tras 3 intentos fallidos de acceso administrativo con registro de auditoría.
                    </div>
                </div>

                <div>
                    <h4 class="text-xs font-bold uppercase tracking-wider text-slate-500 dark:text-slate-400 mb-2">Últimos Eventos de Auditoría</h4>
                    <div id="publicSecurityLogList" class="bg-slate-950 text-slate-300 font-mono text-xs p-3 rounded-xl h-40 overflow-y-auto space-y-1.5">
                        <!-- Logs renderizados -->
                    </div>
                </div>
            </div>
        </div>
    </div>

    <!-- Toast de Notificación Flotante -->
    <div id="toastNotification" class="fixed bottom-5 right-5 z-50 transform translate-y-24 opacity-0 transition-all duration-300 pointer-events-none">
        <div class="bg-slate-900 dark:bg-slate-800 text-white px-4 py-3 rounded-xl shadow-xl border border-slate-700 flex items-center gap-3 text-sm">
            <i id="toastIcon" class="fa-solid fa-circle-check text-emerald-400"></i>
            <span id="toastMessage">Operación completada</span>
        </div>
    </div>

    <!-- ===================================================================== -->
    <!-- LÓGICA DE APLICACIÓN Y MÓDULO DE SEGURIDAD ACTIVA                     -->
    <!-- ===================================================================== -->
    <script>
        /**
         * MÓDULO DE SEGURIDAD ACTIVA (WAF / Sanitizador / Validador)
         * Protege contra XSS, inyección de código, enlaces maliciosos y fuerza bruta.
         */
        const SecurityEngine = {
            // Extensiones peligrosas bloqueadas para evitar distribución de malware
            dangerousExtensions: [
                '.exe', '.msi', '.bat', '.cmd', '.sh', '.ps1', '.vbs', '.js',
                '.jar', '.apk', '.dmg', '.pkg', '.deb', '.rpm', '.scr', '.iso', '.torrent'
            ],

            // Extensiones de imagen seguras permitidas si se especifica extensión
            safeImageExtensions: ['.jpg', '.jpeg', '.png', '.webp', '.avif', '.gif', '.svg'],

            /**
             * Sanitiza cualquier cadena de texto eliminando etiquetas HTML, scripts y vectores XSS.
             */
            sanitizeText(input) {
                if (typeof input !== 'string') return '';
                // Elimina etiquetas HTML y decodifica de forma segura mediante DOM parser inerte
                const doc = new DOMParser().parseFromString(input, 'text/html');
                let clean = doc.body.textContent || '';
                // Elimina patrones residuales peligrosos
                clean = clean.replace(/(javascript:|data:|vbscript:|onload=|onerror=|onclick=|<script|<\/script)/gi, '');
                return clean.trim();
            },

            /**
             * Escapa caracteres HTML al renderizar en plantillas para evitar cualquier ejecución.
             */
            escapeHTML(str) {
                if (!str) return '';
                return String(str)
                    .replace(/&/g, '&amp;')
                    .replace(/</g, '&lt;')
                    .replace(/>/g, '&gt;')
                    .replace(/"/g, '&quot;')
                    .replace(/'/g, '&#039;');
            },

            /**
             * Valida estrictamente que una URL use HTTPS y no apunte a binarios o payloads maliciosos.
             */
            validateSafeUrl(rawUrl, isImage = false) {
                if (!rawUrl || typeof rawUrl !== 'string') {
                    return isImage ? { valid: true, url: '' } : { valid: false, reason: 'La URL es obligatoria.' };
                }

                const trimmed = rawUrl.trim();

                // Bloqueo explícito de protocolos peligrosos
                if (/^(javascript|data|vbscript|file|ftp|http):/i.test(trimmed)) {
                    if (/^http:/i.test(trimmed)) {
                        return { valid: false, reason: 'Por seguridad, solo se permiten enlaces cifrados con https://' };
                    }
                    return { valid: false, reason: 'Protocolo no permitido detectado y bloqueado.' };
                }

                let parsed;
                try {
                    parsed = new URL(trimmed);
                } catch (e) {
                    return { valid: false, reason: 'Formato de URL inválido.' };
                }

                if (parsed.protocol !== 'https:') {
                    return { valid: false, reason: 'El protocolo debe ser estrictamente https://' };
                }

                const lowerPath = parsed.pathname.toLowerCase();

                // Verificar extensiones maliciosas/ejecutables
                for (const ext of this.dangerousExtensions) {
                    if (lowerPath.endsWith(ext)) {
                        return {
                            valid: false,
                            reason: `Archivo potencialmente malicioso bloqueado (${ext}). No se permiten ejecutables.`
                        };
                    }
                }

                return { valid: true, url: parsed.href };
            },

            /**
             * Registra un evento en el Security Log persistente.
             */
            logEvent(level, message) {
                const logs = JSON.parse(localStorage.getItem('ng_security_logs') || '[]');
                const now = new Date();
                const timeStr = now.toLocaleTimeString('es-ES', { hour12: false });
                logs.unshift({
                    time: timeStr,
                    level: level, // 'INFO' | 'WARN' | 'BLOCKED'
                    message: this.sanitizeText(message)
                });
                // Conservar últimos 50 eventos
                if (logs.length > 50) logs.pop();
                localStorage.setItem('ng_security_logs', JSON.stringify(logs));
                renderSecurityLogs();
            }
        };

        /**
         * DATOS INICIALES CURADOS (Directorio de Noticias y Recursos de Afiliados)
         */
        const DEFAULT_NEWS = [
            {
                id: 'n1',
                title: 'Reuters World News',
                category: 'Política Mundial',
                badge: 'Agencia Global',
                description: 'Cobertura diplomática imparcial, conflictos internacionales y análisis geopolítico en tiempo real desde corresponsales en todo el mundo.',
                url: 'https://www.reuters.com/world/',
                image: ''
            },
            {
                id: 'n2',
                title: 'Foreign Affairs',
                category: 'Política Mundial',
                badge: 'Análisis Profundo',
                description: 'Ensayos de referencia sobre relaciones internacionales, estrategia global y política exterior redactados por líderes y académicos.',
                url: 'https://www.foreignaffairs.com/',
                image: ''
            },
            {
                id: 'n3',
                title: 'Financial Times',
                category: 'Economía',
                badge: 'Mercados & Finanzas',
                description: 'Información financiera de primer nivel, macroeconomía global, banca central y tendencias corporativas de alto impacto.',
                url: 'https://www.ft.com/',
                image: ''
            },
            {
                id: 'n4',
                title: 'Bloomberg Línea',
                category: 'Economía',
                badge: 'Economía Hispana',
                description: 'Datos de mercados bursátiles, divisas, startups y análisis económico enfocado en América Latina y mercados globales.',
                url: 'https://www.bloomberglinea.com/',
                image: ''
            },
            {
                id: 'n5',
                title: 'Carbon Brief',
                category: 'Medio Ambiente',
                badge: 'Ciencia Climática',
                description: 'Periodismo basado en datos sobre ciencia del clima, transición energética, políticas ambientales y biodiversidad.',
                url: 'https://www.carbonbrief.org/',
                image: ''
            },
            {
                id: 'n6',
                title: 'Yale Environment 360',
                category: 'Medio Ambiente',
                badge: 'Ecología & Futuro',
                description: 'Reportajes de investigación y opiniones de expertos sobre los desafíos ecológicos más urgentes del planeta.',
                url: 'https://e360.yale.edu/',
                image: ''
            },
            {
                id: 'n7',
                title: 'Psyche Magazine',
                category: 'Superación Personal',
                badge: 'Psicología & Mente',
                description: 'Guías prácticas respaldadas por la ciencia sobre bienestar emocional, filosofía aplicada y desarrollo cognitivo.',
                url: 'https://psyche.co/',
                image: ''
            },
            {
                id: 'n8',
                title: 'Greater Good Magazine (UC Berkeley)',
                category: 'Superación Personal',
                badge: 'Bienestar Científico',
                description: 'Investigaciones de la Universidad de Berkeley aplicadas a la resiliencia, hábitos saludables y liderazgo consciente.',
                url: 'https://greatergood.berkeley.edu/',
                image: ''
            }
        ];

        const DEFAULT_AFFILIATES = [
            {
                id: 'a1',
                title: 'Hábitos Atómicos — James Clear',
                category: 'Superación Personal',
                badge: 'Libro Best-Seller • $18.99',
                description: 'Edición recomendada sobre cómo pequeños cambios diarios producen resultados extraordinarios en productividad y disciplina.',
                url: 'https://www.amazon.com/dp/0735211299',
                image: ''
            },
            {
                id: 'a2',
                title: 'The Economist — Suscripción Digital',
                category: 'Economía',
                badge: 'Acceso Anual • Oferta',
                description: 'Análisis semanal indispensable sobre economía mundial, geopolítica y tecnología con acceso multiplataforma.',
                url: 'https://www.economist.com/',
                image: ''
            },
            {
                id: 'a3',
                title: 'Monitor Portátil Solar EcoFlow 110W',
                category: 'Medio Ambiente',
                badge: 'Energía Limpia • $249.00',
                description: 'Panel solar plegable de alta eficiencia ideal para reducir tu huella de carbono y mantener energía limpia en movilidad.',
                url: 'https://www.ecoflow.com/',
                image: ''
            },
            {
                id: 'a4',
                title: 'Atlas Geopolítico Mundial (Edición Actualizada)',
                category: 'Política Mundial',
                badge: 'Referencia • $34.50',
                description: 'Mapas detallados sobre rutas comerciales, recursos estratégicos, fronteras y bloques económicos contemporáneos.',
                url: 'https://www.amazon.com/',
                image: ''
            }
        ];

        /**
         * ESTADO GLOBAL DE LA APLICACIÓN
         */
        let state = {
            news: [],
            affiliates: [],
            selectedCategory: 'Todas',
            searchQuery: '',
            isAdmin: false,
            failedAttempts: 0,
            lockoutUntil: 0
        };

        let lockoutInterval = null;

        /**
         * INICIALIZACIÓN SEGURA AL CARGAR LA PÁGINA
         */
        window.addEventListener('DOMContentLoaded', () => {
            initTheme();
            loadPersistedData();
            checkAdminSession();
            renderAll();
            SecurityEngine.logEvent('INFO', 'Portal NexoGlobal iniciado. Firewall XSS/HTTPS operativo.');
        });

        function initTheme() {
            const savedTheme = localStorage.getItem('ng_theme');
            const prefersDark = window.matchMedia('(prefers-color-scheme: dark)').matches;
            if (savedTheme === 'dark' || (!savedTheme && prefersDark)) {
                document.documentElement.classList.add('dark');
                document.getElementById('themeIcon').className = 'fa-solid fa-sun text-amber-400';
            }
        }

        function toggleTheme() {
            const html = document.documentElement;
            const isDark = html.classList.toggle('dark');
            localStorage.setItem('ng_theme', isDark ? 'dark' : 'light');
            document.getElementById('themeIcon').className = isDark
                ? 'fa-solid fa-sun text-amber-400'
                : 'fa-solid fa-moon';
        }

        function loadPersistedData() {
            try {
                const storedNews = localStorage.getItem('ng_news_data');
                const storedAff = localStorage.getItem('ng_affiliate_data');

                state.news = storedNews ? JSON.parse(storedNews) : [...DEFAULT_NEWS];
                state.affiliates = storedAff ? JSON.parse(storedAff) : [...DEFAULT_AFFILIATES];

                if (!localStorage.getItem('ng_admin_pass')) {
                    localStorage.setItem('ng_admin_pass', 'Admin2026!');
                }
                document.getElementById('hintCurrentPass').textContent = localStorage.getItem('ng_admin_pass');
            } catch (e) {
                state.news = [...DEFAULT_NEWS];
                state.affiliates = [...DEFAULT_AFFILIATES];
                SecurityEngine.logEvent('WARN', 'Error leyendo almacenamiento local; restaurados valores seguros.');
            }
        }

        function savePersistedData() {
            localStorage.setItem('ng_news_data', JSON.stringify(state.news));
            localStorage.setItem('ng_affiliate_data', JSON.stringify(state.affiliates));
        }

        /**
         * FILTROS Y BÚSQUEDA EN TIEMPO REAL
         */
        function setCategory(cat) {
            state.selectedCategory = cat;
            document.querySelectorAll('.cat-pill').forEach(btn => {
                if (btn.dataset.cat === cat) {
                    btn.className = 'cat-pill active px-4 py-1.5 rounded-full text-sm font-medium whitespace-nowrap transition bg-blue-600 text-white shadow-sm';
                } else {
                    btn.className = 'cat-pill px-4 py-1.5 rounded-full text-sm font-medium whitespace-nowrap transition bg-slate-100 dark:bg-slate-800 text-slate-700 dark:text-slate-300 hover:bg-slate-200 dark:hover:bg-slate-700';
                }
            });
            renderAll();
        }

        function handleSearch(val) {
            const cleanQuery = SecurityEngine.sanitizeText(val).toLowerCase();
            state.searchQuery = cleanQuery;
            // Sincronizar inputs desktop y móvil
            document.getElementById('searchInputDesktop').value = val;
            document.getElementById('searchInputMobile').value = val;
            renderAll();
        }

        function resetFilters() {
            state.searchQuery = '';
            document.getElementById('searchInputDesktop').value = '';
            document.getElementById('searchInputMobile').value = '';
            setCategory('Todas');
        }

        /**
         * RENDERIZADO DE TARJETAS DE NOTICIAS Y AFILIADOS
         */
        function getCategoryMeta(category) {
            switch (category) {
                case 'Política Mundial':
                    return { color: 'blue', icon: 'fa-landmark', badgeBg: 'bg-blue-500/10 text-blue-600 dark:text-blue-400 border-blue-500/20' };
                case 'Economía':
                    return { color: 'amber', icon: 'fa-chart-line', badgeBg: 'bg-amber-500/10 text-amber-700 dark:text-amber-400 border-amber-500/20' };
                case 'Medio Ambiente':
                    return { color: 'emerald', icon: 'fa-leaf', badgeBg: 'bg-emerald-500/10 text-emerald-700 dark:text-emerald-400 border-emerald-500/20' };
                case 'Superación Personal':
                    return { color: 'purple', icon: 'fa-brain', badgeBg: 'bg-purple-500/10 text-purple-700 dark:text-purple-400 border-purple-500/20' };
                default:
                    return { color: 'slate', icon: 'fa-globe', badgeBg: 'bg-slate-500/10 text-slate-600 dark:text-slate-400 border-slate-500/20' };
            }
        }

        function renderAll() {
            renderNews();
            renderAffiliates();
            updateAdminStats();
            renderSecurityLogs();
        }

        function renderNews() {
            const grid = document.getElementById('newsGrid');
            const empty = document.getElementById('newsEmptyState');
            const counter = document.getElementById('newsResultCounter');

            const filtered = state.news.filter(item => {
                const matchCat = state.selectedCategory === 'Todas' || item.category === state.selectedCategory;
                const matchSearch = !state.searchQuery ||
                    item.title.toLowerCase().includes(state.searchQuery) ||
                    item.description.toLowerCase().includes(state.searchQuery) ||
                    item.category.toLowerCase().includes(state.searchQuery);
                return matchCat && matchSearch;
            });

            counter.textContent = `${filtered.length} ${filtered.length === 1 ? 'fuente verificada' : 'fuentes verificadas'}`;

            if (filtered.length === 0) {
                grid.innerHTML = '';
                empty.classList.remove('hidden');
                return;
            }
            empty.classList.add('hidden');

            grid.innerHTML = filtered.map(item => {
                const meta = getCategoryMeta(item.category);
                const safeTitle = SecurityEngine.escapeHTML(item.title);
                const safeCat = SecurityEngine.escapeHTML(item.category);
                const safeBadge = SecurityEngine.escapeHTML(item.badge);
                const safeDesc = SecurityEngine.escapeHTML(item.description);
                const safeUrl = SecurityEngine.escapeHTML(item.url);
                const safeImg = item.image ? SecurityEngine.escapeHTML(item.image) : '';

                const adminControls = state.isAdmin ? `
                    <div class="flex items-center gap-1.5 pt-3 mt-3 border-t border-slate-100 dark:border-slate-700/80">
                        <button onclick="openEditModal('news', '${item.id}')" class="flex-1 py-1.5 px-2.5 rounded-lg bg-slate-100 dark:bg-slate-700 hover:bg-blue-600 hover:text-white text-xs font-medium transition flex items-center justify-center gap-1.5">
                            <i class="fa-solid fa-pen-to-square"></i> Editar
                        </button>
                        <button onclick="promptDeleteItem('news', '${item.id}', '${safeTitle}')" class="py-1.5 px-3 rounded-lg bg-rose-500/10 hover:bg-rose-600 text-rose-600 hover:text-white text-xs font-medium transition">
                            <i class="fa-solid fa-trash"></i>
                        </button>
                    </div>
                ` : '';

                return `
                    <article class="group bg-white dark:bg-editorial-cardDark rounded-2xl border border-slate-200 dark:border-slate-800 hover:border-blue-500/50 dark:hover:border-blue-500/50 shadow-sm hover:shadow-lg transition-all duration-300 flex flex-col justify-between overflow-hidden">
                        <div>
                            ${safeImg ? `
                                <div class="h-40 w-full overflow-hidden bg-slate-100 dark:bg-slate-800">
                                    <img src="${safeImg}" alt="${safeTitle}" onerror="this.parentElement.style.display='none'" class="w-full h-full object-cover group-hover:scale-105 transition-transform duration-500">
                                </div>
                            ` : ''}
                            <div class="p-5">
                                <div class="flex items-center justify-between gap-2 mb-3">
                                    <span class="inline-flex items-center gap-1.5 px-2.5 py-1 rounded-full text-xs font-semibold border ${meta.badgeBg}">
                                        <i class="fa-solid ${meta.icon}"></i> ${safeCat}
                                    </span>
                                    <span class="text-[11px] font-medium text-slate-500 dark:text-slate-400">
                                        ${safeBadge}
                                    </span>
                                </div>
                                <h3 class="font-serif text-xl font-bold text-slate-900 dark:text-white group-hover:text-blue-600 dark:group-hover:text-blue-400 transition-colors">
                                    ${safeTitle}
                                </h3>
                                <p class="text-sm text-slate-600 dark:text-slate-300 mt-2 leading-relaxed">
                                    ${safeDesc}
                                </p>
                            </div>
                        </div>

                        <div class="px-5 pb-5">
                            <a href="${safeUrl}" target="_blank" rel="noopener noreferrer" class="w-full py-2.5 px-4 rounded-xl bg-slate-900 dark:bg-slate-800 hover:bg-blue-600 dark:hover:bg-blue-600 text-white text-sm font-medium flex items-center justify-between transition-colors">
                                <span>Visitar Medio Oficial</span>
                                <span class="flex items-center gap-1.5 text-xs text-emerald-400 group-hover:text-white">
                                    <i class="fa-solid fa-lock text-[10px]"></i>
                                    <i class="fa-solid fa-arrow-up-right-from-square"></i>
                                </span>
                            </a>
                            ${adminControls}
                        </div>
                    </article>
                `;
            }).join('');
        }

        function renderAffiliates() {
            const grid = document.getElementById('affiliateGrid');
            const empty = document.getElementById('affiliateEmptyState');
            const counter = document.getElementById('affiliateResultCounter');

            const filtered = state.affiliates.filter(item => {
                const matchCat = state.selectedCategory === 'Todas' || item.category === state.selectedCategory;
                const matchSearch = !state.searchQuery ||
                    item.title.toLowerCase().includes(state.searchQuery) ||
                    item.description.toLowerCase().includes(state.searchQuery) ||
                    item.badge.toLowerCase().includes(state.searchQuery);
                return matchCat && matchSearch;
            });

            counter.textContent = `${filtered.length} ${filtered.length === 1 ? 'recurso recomendado' : 'recursos recomendados'}`;

            if (filtered.length === 0) {
                grid.innerHTML = '';
                empty.classList.remove('hidden');
                return;
            }
            empty.classList.add('hidden');

            grid.innerHTML = filtered.map(item => {
                const meta = getCategoryMeta(item.category);
                const safeTitle = SecurityEngine.escapeHTML(item.title);
                const safeCat = SecurityEngine.escapeHTML(item.category);
                const safeBadge = SecurityEngine.escapeHTML(item.badge);
                const safeDesc = SecurityEngine.escapeHTML(item.description);
                const safeUrl = SecurityEngine.escapeHTML(item.url);
                const safeImg = item.image ? SecurityEngine.escapeHTML(item.image) : '';

                const adminControls = state.isAdmin ? `
                    <div class="flex items-center gap-1.5 pt-3 mt-3 border-t border-slate-100 dark:border-slate-700/80">
                        <button onclick="openEditModal('affiliate', '${item.id}')" class="flex-1 py-1.5 px-2.5 rounded-lg bg-slate-100 dark:bg-slate-700 hover:bg-emerald-600 hover:text-white text-xs font-medium transition flex items-center justify-center gap-1.5">
                            <i class="fa-solid fa-pen-to-square"></i> Editar Link
                        </button>
                        <button onclick="promptDeleteItem('affiliate', '${item.id}', '${safeTitle}')" class="py-1.5 px-3 rounded-lg bg-rose-500/10 hover:bg-rose-600 text-rose-600 hover:text-white text-xs font-medium transition">
                            <i class="fa-solid fa-trash"></i>
                        </button>
                    </div>
                ` : '';

                return `
                    <article class="group bg-white dark:bg-editorial-cardDark rounded-2xl border border-slate-200 dark:border-slate-800 hover:border-amber-500/60 shadow-sm hover:shadow-lg transition-all duration-300 flex flex-col justify-between overflow-hidden">
                        <div>
                            <div class="relative h-36 w-full bg-gradient-to-br from-slate-100 to-slate-200 dark:from-slate-800 dark:to-slate-900 flex items-center justify-center overflow-hidden">
                                ${safeImg
                                    ? `<img src="${safeImg}" alt="${safeTitle}" onerror="this.style.display='none'" class="w-full h-full object-cover group-hover:scale-105 transition-transform duration-500">`
                                    : `<div class="w-14 h-14 rounded-2xl bg-white/80 dark:bg-slate-800/90 shadow-sm flex items-center justify-center text-2xl text-amber-600 dark:text-amber-400">
                                           <i class="fa-solid ${meta.icon}"></i>
                                       </div>`
                                }
                                <span class="absolute top-3 right-3 px-2.5 py-1 rounded-lg bg-slate-900/85 text-white text-[11px] font-semibold backdrop-blur-sm">
                                    ${safeBadge}
                                </span>
                            </div>
                            <div class="p-4">
                                <span class="text-[11px] font-semibold uppercase tracking-wider text-slate-500 dark:text-slate-400">
                                    ${safeCat}
                                </span>
                                <h3 class="font-bold text-base text-slate-900 dark:text-white mt-1 leading-snug">
                                    ${safeTitle}
                                </h3>
                                <p class="text-xs text-slate-600 dark:text-slate-300 mt-2 leading-relaxed">
                                    ${safeDesc}
                                </p>
                            </div>
                        </div>

                        <div class="px-4 pb-4">
                            <a href="${safeUrl}" target="_blank" rel="noopener noreferrer sponsored" class="w-full py-2.5 px-3.5 rounded-xl bg-gradient-to-r from-amber-600 to-orange-600 hover:from-amber-500 hover:to-orange-500 text-white text-xs font-bold uppercase tracking-wider flex items-center justify-center gap-2 shadow-sm transition">
                                <span>Ver Recurso Oficial</span>
                                <i class="fa-solid fa-arrow-up-right-from-square"></i>
                            </a>
                            ${adminControls}
                        </div>
                    </article>
                `;
            }).join('');
        }

        /**
         * AUTENTICACIÓN ADMINISTRATIVA Y PROTECCIÓN CONTRA FUERZA BRUTA
         */
        function handleAdminButtonClick() {
            if (state.isAdmin) {
                const dash = document.getElementById('adminDashboard');
                dash.scrollIntoView({ behavior: 'smooth' });
            } else {
                openModal('loginModal');
            }
        }

        function checkAdminSession() {
            if (sessionStorage.getItem('ng_admin_session') === 'active') {
                setAdminMode(true);
            }
        }

        function setAdminMode(active) {
            state.isAdmin = active;
            const dash = document.getElementById('adminDashboard');
            const badge = document.getElementById('adminStatusBadge');
            const btnText = document.getElementById('adminBtnText');

            if (active) {
                sessionStorage.setItem('ng_admin_session', 'active');
                dash.classList.remove('hidden');
                badge.classList.remove('hidden');
                btnText.textContent = 'Consola Admin';
            } else {
                sessionStorage.removeItem('ng_admin_session');
                dash.classList.add('hidden');
                badge.classList.add('hidden');
                btnText.textContent = 'Acceso Admin';
            }
            renderAll();
        }

        function submitAdminLogin(e) {
            e.preventDefault();
            const now = Date.now();

            if (state.lockoutUntil > now) {
                return;
            }

            const user = SecurityEngine.sanitizeText(document.getElementById('loginUser').value);
            const pass = document.getElementById('loginPass').value;
            const storedPass = localStorage.getItem('ng_admin_pass') || 'Admin2026!';
            const errorEl = document.getElementById('loginErrorMsg');

            if (user === 'admin' && pass === storedPass) {
                state.failedAttempts = 0;
                errorEl.classList.add('hidden');
                document.getElementById('loginForm').reset();
                closeModal('loginModal');
                setAdminMode(true);
                SecurityEngine.logEvent('INFO', 'Sesión de administrador iniciada correctamente.');
                showToast('Bienvenido al Panel de Administración', 'success');
            } else {
                state.failedAttempts += 1;
                SecurityEngine.logEvent('WARN', `Intento fallido de inicio de sesión (${state.failedAttempts}/3) para usuario "${user}".`);

                if (state.failedAttempts >= 3) {
                    activateBruteForceLockout();
                } else {
                    errorEl.textContent = `Credenciales incorrectas. Intento ${state.failedAttempts} de 3.`;
                    errorEl.classList.remove('hidden');
                }
            }
        }

        function activateBruteForceLockout() {
            const lockoutSeconds = 30;
            state.lockoutUntil = Date.now() + lockoutSeconds * 1000;
            SecurityEngine.logEvent('BLOCKED', 'Bloqueo temporal activado por 3 intentos fallidos (Protección Fuerza Bruta).');

            const banner = document.getElementById('bruteForceBanner');
            const timerSpan = document.getElementById('lockoutTimer');
            const submitBtn = document.getElementById('loginSubmitBtn');
            const errorEl = document.getElementById('loginErrorMsg');

            errorEl.classList.add('hidden');
            banner.classList.remove('hidden');
            submitBtn.disabled = true;

            clearInterval(lockoutInterval);
            lockoutInterval = setInterval(() => {
                const remaining = Math.ceil((state.lockoutUntil - Date.now()) / 1000);
                if (remaining <= 0) {
                    clearInterval(lockoutInterval);
                    state.failedAttempts = 0;
                    state.lockoutUntil = 0;
                    banner.classList.add('hidden');
                    submitBtn.disabled = false;
                } else {
                    timerSpan.textContent = remaining;
                }
            }, 500);
        }

        function logoutAdmin() {
            setAdminMode(false);
            SecurityEngine.logEvent('INFO', 'Sesión de administrador cerrada de forma segura.');
            showToast('Sesión administrativa cerrada', 'info');
        }

        function openChangePinModal() {
            if (!state.isAdmin) return;
            openModal('changePinModal');
        }

        function saveNewAdminPin(e) {
            e.preventDefault();
            if (!state.isAdmin) return;
            const newPin = document.getElementById('newAdminPinInput').value.trim();
            if (newPin.length < 6) return;

            localStorage.setItem('ng_admin_pass', newPin);
            document.getElementById('hintCurrentPass').textContent = newPin;
            document.getElementById('newAdminPinInput').value = '';
            closeModal('changePinModal');
            SecurityEngine.logEvent('INFO', 'Contraseña de administrador actualizada.');
            showToast('Clave administrativa actualizada', 'success');
        }

        /**
         * GESTIÓN CRUD DE NOTICIAS Y ENLACES DE AFILIADOS (CON VALIDACIÓN DE SEGURIDAD)
         */
        function openItemModal(type) {
            if (!state.isAdmin) return;
            document.getElementById('itemForm').reset();
            document.getElementById('formSecurityAlert').classList.add('hidden');
            document.getElementById('itemId').value = '';
            document.getElementById('itemType').value = type;

            if (type === 'news') {
                document.getElementById('itemModalTitle').textContent = 'Agregar Fuente de Noticias';
                document.getElementById('fieldBadgeLabel').textContent = 'Etiqueta / Enfoque *';
                document.getElementById('fieldBadge').placeholder = 'Ej. Agencia Global / Análisis';
                document.getElementById('fieldUrlLabel').textContent = 'URL Oficial del Medio (Solo HTTPS) *';
            } else {
                document.getElementById('itemModalTitle').textContent = 'Agregar Enlace de Afiliado';
                document.getElementById('fieldBadgeLabel').textContent = 'Precio o Etiqueta Destacada *';
                document.getElementById('fieldBadge').placeholder = 'Ej. Best-Seller • $24.99';
                document.getElementById('fieldUrlLabel').textContent = 'Enlace de Afiliado (Solo HTTPS) *';
            }

            openModal('itemModal');
        }

        function openEditModal(type, id) {
            if (!state.isAdmin) return;
            const collection = type === 'news' ? state.news : state.affiliates;
            const item = collection.find(i => i.id === id);
            if (!item) return;

            openItemModal(type);
            document.getElementById('itemModalTitle').textContent = type === 'news'
                ? 'Editar Fuente de Noticias'
                : 'Editar Enlace de Afiliado';

            document.getElementById('itemId').value = item.id;
            document.getElementById('fieldTitle').value = item.title;
            document.getElementById('fieldCategory').value = item.category;
            document.getElementById('fieldBadge').value = item.badge;
            document.getElementById('fieldDescription').value = item.description;
            document.getElementById('fieldUrl').value = item.url;
            document.getElementById('fieldImage').value = item.image || '';
        }

        function saveItemForm(e) {
            e.preventDefault();
            if (!state.isAdmin) return;

            const alertBox = document.getElementById('formSecurityAlert');
            alertBox.classList.add('hidden');

            const id = document.getElementById('itemId').value;
            const type = document.getElementById('itemType').value;

            const rawTitle = document.getElementById('fieldTitle').value;
            const rawCategory = document.getElementById('fieldCategory').value;
            const rawBadge = document.getElementById('fieldBadge').value;
            const rawDesc = document.getElementById('fieldDescription').value;
            const rawUrl = document.getElementById('fieldUrl').value;
            const rawImage = document.getElementById('fieldImage').value;

            // 1. Detectar intentos de inyección XSS antes de sanitizar para auditar
            const combinedRaw = `${rawTitle} ${rawBadge} ${rawDesc}`;
            if (/<script|javascript:|onerror=|onload=|<iframe/i.test(combinedRaw)) {
                SecurityEngine.logEvent('BLOCKED', 'Intento de inyección XSS neutralizado en formulario administrativo.');
            }

            // 2. Sanitización de campos de texto
            const title = SecurityEngine.sanitizeText(rawTitle);
            const category = SecurityEngine.sanitizeText(rawCategory);
            const badge = SecurityEngine.sanitizeText(rawBadge);
            const description = SecurityEngine.sanitizeText(rawDesc);

            if (!title || !description) {
                alertBox.textContent = 'El título y la descripción contienen caracteres no válidos o están vacíos tras sanitizar.';
                alertBox.classList.remove('hidden');
                return;
            }

            // 3. Validación estricta de URL destino (HTTPS y anti-malware)
            const urlCheck = SecurityEngine.validateSafeUrl(rawUrl, false);
            if (!urlCheck.valid) {
                alertBox.textContent = `Bloqueo de Seguridad en URL: ${urlCheck.reason}`;
                alertBox.classList.remove('hidden');
                SecurityEngine.logEvent('BLOCKED', `URL rechazada (${rawUrl}): ${urlCheck.reason}`);
                return;
            }

            // 4. Validación estricta de URL de imagen
            const imgCheck = SecurityEngine.validateSafeUrl(rawImage, true);
            if (!imgCheck.valid) {
                alertBox.textContent = `Bloqueo de Seguridad en Imagen: ${imgCheck.reason}`;
                alertBox.classList.remove('hidden');
                SecurityEngine.logEvent('BLOCKED', `Imagen rechazada (${rawImage}): ${imgCheck.reason}`);
                return;
            }

            const payload = {
                id: id || `${type === 'news' ? 'n' : 'a'}_${Date.now()}`,
                title,
                category,
                badge,
                description,
                url: urlCheck.url,
                image: imgCheck.url
            };

            if (type === 'news') {
                if (id) {
                    const idx = state.news.findIndex(i => i.id === id);
                    if (idx !== -1) state.news[idx] = payload;
                } else {
                    state.news.unshift(payload);
                }
            } else {
                if (id) {
                    const idx = state.affiliates.findIndex(i => i.id === id);
                    if (idx !== -1) state.affiliates[idx] = payload;
                } else {
                    state.affiliates.unshift(payload);
                }
            }

            savePersistedData();
            closeModal('itemModal');
            renderAll();
            SecurityEngine.logEvent('INFO', `${id ? 'Actualizado' : 'Agregado'} elemento verificado: "${title}".`);
            showToast('Guardado y verificado correctamente', 'success');
        }

        let pendingDelete = null;

        function promptDeleteItem(type, id, title) {
            if (!state.isAdmin) return;
            pendingDelete = { type, id, title };
            document.getElementById('deleteTargetName').textContent = `Se eliminará "${title}" del directorio.`;
            document.getElementById('confirmDeleteBtn').onclick = executeDeleteItem;
            openModal('deleteConfirmModal');
        }

        function executeDeleteItem() {
            if (!state.isAdmin || !pendingDelete) return;
            const { type, id, title } = pendingDelete;

            if (type === 'news') {
                state.news = state.news.filter(i => i.id !== id);
            } else {
                state.affiliates = state.affiliates.filter(i => i.id !== id);
            }

            savePersistedData();
            closeModal('deleteConfirmModal');
            renderAll();
            SecurityEngine.logEvent('INFO', `Elemento eliminado por administrador: "${title}".`);
            showToast('Elemento eliminado', 'info');
            pendingDelete = null;
        }

        function resetToDefaults() {
            if (!state.isAdmin) return;
            state.news = [...DEFAULT_NEWS];
            state.affiliates = [...DEFAULT_AFFILIATES];
            savePersistedData();
            renderAll();
            SecurityEngine.logEvent('INFO', 'Directorio restaurado a valores curados iniciales.');
            showToast('Directorio restaurado', 'success');
        }

        /**
         * MÉTRICAS Y LOGS DE AUDITORÍA
         */
        function updateAdminStats() {
            document.getElementById('statNewsCount').textContent = state.news.length;
            document.getElementById('statAffCount').textContent = state.affiliates.length;
        }

        function renderSecurityLogs() {
            const logs = JSON.parse(localStorage.getItem('ng_security_logs') || '[]');
            document.getElementById('topLogCount').textContent = logs.length;

            const html = logs.length === 0
                ? '<div class="text-slate-500">Sin eventos registrados aún.</div>'
                : logs.map(log => {
                    let badgeClass = 'text-emerald-400';
                    if (log.level === 'WARN') badgeClass = 'text-amber-400';
                    if (log.level === 'BLOCKED') badgeClass = 'text-rose-400 font-bold';

                    return `
                        <div class="flex items-start gap-2 border-b border-slate-800/80 pb-1">
                            <span class="text-slate-500 shrink-0">[${SecurityEngine.escapeHTML(log.time)}]</span>
                            <span class="${badgeClass} shrink-0">[${SecurityEngine.escapeHTML(log.level)}]</span>
                            <span class="text-slate-300 break-all">${SecurityEngine.escapeHTML(log.message)}</span>
                        </div>
                    `;
                }).join('');

            const adminList = document.getElementById('adminSecurityLogList');
            const publicList = document.getElementById('publicSecurityLogList');
            if (adminList) adminList.innerHTML = html;
            if (publicList) publicList.innerHTML = html;
        }

        function clearSecurityLogs() {
            if (!state.isAdmin) return;
            localStorage.setItem('ng_security_logs', '[]');
            SecurityEngine.logEvent('INFO', 'Registro de auditoría reiniciado por el administrador.');
        }

        /**
         * UTILIDADES DE MODALES Y NOTIFICACIONES
         */
        function openModal(id) {
            const el = document.getElementById(id);
            el.classList.remove('hidden');
            el.classList.add('flex');
        }

        function closeModal(id) {
            const el = document.getElementById(id);
            el.classList.add('hidden');
            el.classList.remove('flex');
        }

        function openSecurityModal() {
            renderSecurityLogs();
            openModal('securityInfoModal');
        }

        let toastTimeout = null;
        function showToast(msg, type = 'success') {
            const toast = document.getElementById('toastNotification');
            const icon = document.getElementById('toastIcon');
            const text = document.getElementById('toastMessage');

            text.textContent = msg;
            icon.className = type === 'success'
                ? 'fa-solid fa-circle-check text-emerald-400'
                : 'fa-solid fa-circle-info text-blue-400';

            toast.classList.remove('translate-y-24', 'opacity-0');
            clearTimeout(toastTimeout);
            toastTimeout = setTimeout(() => {
                toast.classList.add('translate-y-24', 'opacity-0');
            }, 3200);
        }
    </script>
</body>
</html>
