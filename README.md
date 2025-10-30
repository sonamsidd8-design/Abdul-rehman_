<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Edutopia - Quick Learning Hub</title>
    <!-- Load Tailwind CSS -->
    <script src="https://cdn.tailwindcss.com"></script>
    <!-- Use Inter Font -->
    <style>
        @import url('https://fonts.googleapis.com/css2?family=Inter:wght@100..900&display=swap');
        body {
            font-family: 'Inter', sans-serif;
            background-color: #f7f9fb; /* Light background */
        }
        .accordion-content {
            max-height: 0;
            transition: max-height 0.3s ease-in-out, padding 0.3s ease-in-out;
            overflow: hidden;
            padding-top: 0;
            padding-bottom: 0;
        }
        .accordion-content.active {
            max-height: 500px; /* Adjusted to handle content height */
            padding-top: 1rem;
            padding-bottom: 1rem;
        }
        /* Custom styling for the hidden state during filtering */
        .note-card.hidden {
            display: none !important;
        }
    </style>
</head>
<body class="min-h-screen">

    <!-- Header -->
    <header class="bg-gradient-to-r from-sky-500 to-indigo-600 shadow-lg fixed w-full z-30">
        <div class="max-w-4xl mx-auto p-4 flex justify-between items-center">
            <h1 class="text-3xl font-extrabold text-white tracking-tight">
                Edutopia
            </h1>
            <nav>
                <!-- Icon for Menu (Mobile) -->
                <button id="menu-button" class="text-white p-2 rounded-lg hover:bg-white hover:bg-opacity-20 transition md:hidden">
                    <svg class="w-6 h-6" fill="none" stroke="currentColor" viewBox="0 0 24 24" xmlns="http://www.w3.org/2000/svg"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M4 6h16M4 12h16m-7 6h7"></path></svg>
                </button>
                <!-- Desktop Navigation -->
                <div id="nav-menu" class="hidden md:flex md:space-x-4">
                    <a href="#" class="text-white hover:text-sky-200 transition font-medium">Home</a>
                    <a href="#" class="text-white hover:text-sky-200 transition font-medium">Subjects</a>
                    <a href="#" class="text-white hover:text-sky-200 transition font-medium">About</a>
                </div>
            </nav>
        </div>
    </header>

    <!-- Mobile Menu Overlay -->
    <div id="mobile-menu-overlay" class="fixed inset-0 bg-gray-900 bg-opacity-75 z-40 hidden md:hidden">
        <div class="absolute top-0 right-0 p-4">
            <button id="close-menu-button" class="text-white p-2">
                <svg class="w-8 h-8" fill="none" stroke="currentColor" viewBox="0 0 24 24" xmlns="http://www.w3.org/2000/svg"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M6 18L18 6M6 6l12 12"></path></svg>
            </button>
        </div>
        <div class="flex flex-col items-center justify-center h-full space-y-8">
            <a href="#" class="text-white text-3xl font-semibold hover:text-sky-400 transition">Home</a>
            <a href="#" class="text-white text-3xl font-semibold hover:text-sky-400 transition">Subjects</a>
            <a href="#" class="text-white text-3xl font-semibold hover:text-sky-400 transition">About</a>
        </div>
    </div>


    <!-- Main Content Area with Header Padding -->
    <main class="max-w-4xl mx-auto p-4 sm:p-6 pt-24 md:pt-28"> 
        <section class="mb-8 p-6 bg-white rounded-xl shadow-lg border-l-4 border-indigo-500">
            <h2 class="text-2xl sm:text-3xl font-bold text-gray-800 mb-2">Welcome to Your Quick Learning Hub!</h2>
            <p class="text-gray-600">Access summarized notes and key concepts for various academic subjects below. Use the search bar to find topics quickly.</p>
        </section>

        <!-- New Search Bar Section -->
        <section class="mb-8">
            <div class="relative">
                <input type="text" id="notes-search" placeholder="Search notes by keyword or subject title (e.g., 'Bretton Woods', 'Photosynthesis')..."
                       class="w-full p-4 pl-12 border-2 border-gray-300 rounded-xl focus:border-indigo-500 focus:ring-1 focus:ring-indigo-500 transition shadow-md text-gray-700">
                <svg class="absolute left-4 top-1/2 transform -translate-y-1/2 w-5 h-5 text-gray-400" fill="none" stroke="currentColor" viewBox="0 0 24 24" xmlns="http://www.w3.org/2000/svg"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M21 21l-6-6m2-5a7 7 0 11-14 0 7 7 0 0114 0z"></path></svg>
            </div>
        </section>

        <!-- Accordion/Notes Section -->
        <section id="notes-accordion" class="space-y-4">

            <!-- Card 1: History -->
            <div class="note-card bg-white shadow-xl rounded-xl overflow-hidden transition-all duration-300 hover:shadow-2xl">
                <button class="w-full text-left p-5 flex justify-between items-center focus:outline-none bg-indigo-100 hover:bg-indigo-200 transition duration-150" data-target="history-content">
                    <span class="text-xl font-semibold text-indigo-700">History: The Making of a Global World</span>
                    <svg class="w-6 h-6 text-indigo-700 transform transition-transform duration-300 rotate-0" data-arrow="history-content" fill="none" stroke="currentColor" viewBox="0 0 24 24" xmlns="http://www.w3.org/2000/svg"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M19 9l-7 7-7-7"></path></svg>
                </button>
                <div id="history-content" class="accordion-content">
                    <div class="px-5 text-gray-700 content-text">
                        <ul class="list-disc list-inside space-y-2 text-sm sm:text-base">
                            <li>**Pre-Modern Flows:** Trade, migration, and the movement of ideas via routes like the Silk Routes (active until the 15th Century).</li>
                            <li>**Conquest & Disease:** European conquest of the Americas was facilitated by **smallpox** and other germs, to which natives had no immunity.</li>
                            <li>**19th Century Flows:** Defined by the movement of **Trade (goods), Labour (migration for work), and Capital (investment)**.</li>
                            <li>**Corn Laws:** Abolition in Britain led to mass industrial growth, but ruined local farming, driving mass migration.</li>
                            <li>**Rinderpest (Cattle Plague):** Spread in Africa in the late 1880s, enabling European colonization by crippling African livelihoods.</li>
                            <li>**Post-War Settlement:** The **Bretton Woods Institutions (IMF & World Bank)** were established to stabilize the global economy post-WWII.</li>
                        </ul>
                    </div>
                </div>
            </div>

            <!-- Card 2: Science - Photosynthesis -->
            <div class="note-card bg-white shadow-xl rounded-xl overflow-hidden transition-all duration-300 hover:shadow-2xl">
                <button class="w-full text-left p-5 flex justify-between items-center focus:outline-none bg-teal-100 hover:bg-teal-200 transition duration-150" data-target="science-content">
                    <span class="text-xl font-semibold text-teal-700">Science: The Process of Photosynthesis</span>
                    <svg class="w-6 h-6 text-teal-700 transform transition-transform duration-300 rotate-0" data-arrow="science-content" fill="none" stroke="currentColor" viewBox="0 0 24 24" xmlns="http://www.w3.org/2000/svg"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M19 9l-7 7-7-7"></path></svg>
                </button>
                <div id="science-content" class="accordion-content">
                    <div class="px-5 text-gray-700 content-text">
                        <p class="text-center font-mono text-lg mb-4 text-teal-900 bg-teal-50 p-2 rounded-lg">
                            $$6\text{CO}_2 + 6\text{H}_2\text{O} + \text{Light Energy} \to \text{C}_6\text{H}_{12}\text{O}_6 + 6\text{O}_2$$
                        </p>
                        <ul class="list-disc list-inside space-y-2 text-sm sm:text-base">
                            <li>**Definition:** Process used by plants to convert light energy into chemical energy (food).</li>
                            <li>**Raw Materials:** Carbon Dioxide ($\text{CO}_2$) from the air and Water ($\text{H}_2\text{O}$) from the soil.</li>
                            <li>**Product:** Glucose ($\text{C}_6\text{H}_{12}\text{O}_6$) (food) and Oxygen ($\text{O}_2$) (released).</li>
                            <li>**Site:** Occurs in the **chloroplasts** of plant cells, specifically using the green pigment **chlorophyll** to trap sunlight.</li>
                        </ul>
                    </div>
                </div>
            </div>

            <!-- Card 3: Mathematics - Quadratic Equations -->
            <div class="note-card bg-white shadow-xl rounded-xl overflow-hidden transition-all duration-300 hover:shadow-2xl">
                <button class="w-full text-left p-5 flex justify-between items-center focus:outline-none bg-pink-100 hover:bg-pink-200 transition duration-150" data-target="math-content">
                    <span class="text-xl font-semibold text-pink-700">Math: Solving Quadratic Equations</span>
                    <svg class="w-6 h-6 text-pink-700 transform transition-transform duration-300 rotate-0" data-arrow="math-content" fill="none" stroke="currentColor" viewBox="0 0 24 24" xmlns="http://www.w3.org/2000/svg"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M19 9l-7 7-7-7"></path></svg>
                </button>
                <div id="math-content" class="accordion-content">
                    <div class="px-5 text-gray-700 content-text">
                        <p class="mb-4 text-sm sm:text-base">
                            The standard form of a quadratic equation is $\text{ax}^2 + \text{bx} + \text{c} = 0$, where $\text{a} \ne 0$.
                        </p>
                        <h4 class="font-semibold text-pink-900 mb-2">Quadratic Formula:</h4>
                        <p class="text-center font-mono text-lg mb-4 text-pink-900 bg-pink-50 p-2 rounded-lg">
                            $$x = \frac{-b \pm \sqrt{b^2 - 4ac}}{2a}$$
                        </p>
                        <h4 class="font-semibold text-pink-900 mb-2">Discriminant (D):</h4>
                        <ul class="list-disc list-inside space-y-2 text-sm sm:text-base">
                            <li>$D = b^2 - 4ac$. Used to determine the nature of the roots.</li>
                            <li>If $D > 0$, there are two distinct real roots.</li>
                            <li>If $D = 0$, there is one repeated real root.</li>
                            <li>If $D < 0$, there are no real roots.</li>
                        </ul>
                    </div>
                </div>
            </div>

            <!-- Card 4: Economics - Sectors of Indian Economy (New Content) -->
            <div class="note-card bg-white shadow-xl rounded-xl overflow-hidden transition-all duration-300 hover:shadow-2xl">
                <button class="w-full text-left p-5 flex justify-between items-center focus:outline-none bg-yellow-100 hover:bg-yellow-200 transition duration-150" data-target="economics-content">
                    <span class="text-xl font-semibold text-yellow-800">Economics: Sectors of the Indian Economy</span>
                    <svg class="w-6 h-6 text-yellow-800 transform transition-transform duration-300 rotate-0" data-arrow="economics-content" fill="none" stroke="currentColor" viewBox="0 0 24 24" xmlns="http://www.w3.org/2000/svg"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M19 9l-7 7-7-7"></path></svg>
                </button>
                <div id="economics-content" class="accordion-content">
                    <div class="px-5 text-gray-700 content-text">
                        <ul class="list-disc list-inside space-y-2 text-sm sm:text-base">
                            <li>**Primary Sector:** Activities involving the direct use of natural resources (e.g., agriculture, fishing, mining).</li>
                            <li>**Secondary Sector (Industrial):** Manufacturing and processing raw materials into finished goods (e.g., factory work, construction).</li>
                            <li>**Tertiary Sector (Service):** Provides support services rather than goods. It is the **largest GDP contributor** (e.g., banking, transport, education, software).</li>
                            <li>**Disguised Unemployment:** A situation where more people are employed than actually required (common in the Primary Sector in India).</li>
                        </ul>
                    </div>
                </div>
            </div>

        </section>
    </main>

    <!-- Footer -->
    <footer class="mt-12 p-4 bg-gray-800 text-white">
        <div class="max-w-4xl mx-auto text-center text-sm">
            &copy; 2025 Edutopia Learning Hub. All rights reserved. Made with 💖 and a new Search Bar!
        </div>
    </footer>


    <script>
        // --- Accordion Logic ---
        document.querySelectorAll('[data-target]').forEach(button => {
            button.addEventListener('click', () => {
                const targetId = button.getAttribute('data-target');
                const targetContent = document.getElementById(targetId);
                const arrowIcon = document.querySelector(`[data-arrow="${targetId}"]`);

                // Check if the content is currently active
                const isActive = targetContent.classList.contains('active');

                // Close all other active accordions first (optional, but good practice)
                document.querySelectorAll('.accordion-content.active').forEach(content => {
                    if (content.id !== targetId) {
                        content.classList.remove('active');
                        // Find the corresponding arrow and rotate it back
                        const correspondingArrow = document.querySelector(`[data-arrow="${content.id}"]`);
                        if(correspondingArrow) correspondingArrow.classList.remove('rotate-180');
                    }
                });
                
                // Toggle the clicked accordion
                if (isActive) {
                    targetContent.classList.remove('active');
                    arrowIcon.classList.remove('rotate-180');
                } else {
                    targetContent.classList.add('active');
                    arrowIcon.classList.add('rotate-180');
                }
            });
        });

        // --- Mobile Menu Logic ---
        const menuButton = document.getElementById('menu-button');
        const closeMenuButton = document.getElementById('close-menu-button');
        const mobileMenuOverlay = document.getElementById('mobile-menu-overlay');

        menuButton.addEventListener('click', () => {
            mobileMenuOverlay.classList.remove('hidden');
        });

        closeMenuButton.addEventListener('click', () => {
            mobileMenuOverlay.classList.add('hidden');
        });

        // Close menu when a link inside it is clicked
        document.querySelectorAll('#mobile-menu-overlay a').forEach(link => {
            link.addEventListener('click', () => {
                mobileMenuOverlay.classList.add('hidden');
            });
        });


        // --- New Search/Filter Logic ---
        const searchInput = document.getElementById('notes-search');
        const noteCards = document.querySelectorAll('.note-card');

        searchInput.addEventListener('input', (event) => {
            const searchTerm = event.target.value.toLowerCase().trim();

            noteCards.forEach(card => {
                // Get the text from the title button and the content div
                const titleText = card.querySelector('button span').textContent.toLowerCase();
                const contentText = card.querySelector('.content-text').textContent.toLowerCase();

                // Check if the search term is found in either the title or the content
                if (titleText.includes(searchTerm) || contentText.includes(searchTerm)) {
                    card.classList.remove('hidden');
                } else {
                    card.classList.add('hidden');
                }
            });
        });
        
    </script>
    
    <!-- Include MathJax for LaTeX rendering (required for math formulas) -->
    <script>
        // Wait for the window to load before loading MathJax
        window.addEventListener('load', () => {
             const script = document.createElement('script');
             script.src = 'https://cdn.jsdelivr.net/npm/mathjax@3/es5/tex-mml-chtml.js';
             script.async = true;
             document.head.appendChild(script);
        });
    </script>

</body>
</html>

