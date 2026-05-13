<!doctype html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Tiger Stream Overlay</title>
    <!-- Fonts -->
    <link href="https://fonts.googleapis.com/css2?family=Space+Grotesk:wght@300;400;500;700;900&family=Inter:wght@400;700&display=swap" rel="stylesheet">
    <!-- Tailwind CSS SDK -->
    <script src="https://cdn.tailwindcss.com"></script>
    <script>
        tailwind.config = {
            theme: {
                extend: {
                    fontFamily: {
                        display: ['Space Grotesk', 'sans-serif'],
                        sans: ['Inter', 'sans-serif'],
                    },
                }
            }
        }
    </script>
    <style>
        @keyframes ember-float {
            0% { transform: translateY(0) translateX(0) rotate(0); opacity: 0; }
            20% { opacity: 0.8; }
            100% { transform: translateY(-100vh) translateX(20px) rotate(360deg); opacity: 0; }
        }
        .ember {
            position: absolute;
            bottom: -10px;
            background: radial-gradient(circle, #ef4444 0%, transparent 70%);
            border-radius: 50%;
            pointer-events: none;
            animation: ember-float var(--duration) linear infinite;
            animation-delay: var(--delay);
        }
        body {
            background-color: black;
            color: white;
            overflow: hidden;
            margin: 0;
            padding: 0;
        }
        .text-glow {
            text-shadow: 0 0 20px rgba(239, 68, 68, 0.4);
        }
        [box-shadow] {
            box-shadow: 0 0 20px rgba(239, 68, 68, 0.2);
        }
        .modal-active {
            display: flex !important;
        }
        input::placeholder {
            color: rgba(255, 255, 255, 0.2);
        }
    </style>
</head>
<body class="font-display select-none">
    <!-- Background Layers -->
    <div id="bg-container" class="fixed inset-0 overflow-hidden pointer-events-none">
        <div class="absolute inset-0 bg-[radial-gradient(circle_at_center,_#450a0a_0%,_#000000_100%)] opacity-50 z-0"></div>
    </div>

    <!-- Auth Section (Top Left) -->
    <div class="absolute top-6 left-6 z-50">
        <div id="auth-loading" class="w-10 h-10 rounded-full bg-white/5 animate-pulse hidden"></div>
        <div id="auth-guest" class="hidden">
            <button onclick="signIn()" class="flex items-center gap-2 bg-red-600 hover:bg-red-500 text-white px-4 py-2 rounded-xl font-bold text-sm transition-all active:scale-95 shadow-lg shadow-red-600/20 backdrop-blur-sm">
                <svg xmlns="http://www.w3.org/2000/svg" width="18" height="18" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><path d="M15 3h4a2 2 0 0 1 2 2v14a2 2 0 0 1-2 2h-4"></path><polyline points="10 17 15 12 10 7"></polyline><line x1="15" y1="12" x2="3" y2="12"></line></svg>
                Sign In
            </button>
        </div>
        <div id="auth-user" class="hidden flex items-center gap-3 bg-white/5 hover:bg-white/10 border border-white/10 p-1.5 pr-4 rounded-full backdrop-blur-md transition-colors group cursor-pointer" onclick="openProfileModal()">
            <img id="user-avatar" src="" alt="Avatar" class="w-8 h-8 rounded-full border border-white/20">
            <div class="flex flex-col">
                <span id="user-name" class="text-xs font-bold text-white/90 truncate max-w-[120px] group-hover:text-red-500 transition-colors"></span>
                <span class="text-[10px] text-white/40 font-bold uppercase tracking-wider">Edit Profile</span>
            </div>
        </div>
    </div>

    <!-- Top Navigation Menus -->
    <div class="absolute top-6 left-0 right-0 z-40 flex items-center justify-center pointer-events-none">
        <div class="flex items-center gap-2 bg-white/5 border border-white/10 p-1.5 rounded-2xl backdrop-blur-md pointer-events-auto shadow-2xl">
            <button onclick="openMenu('info')" class="flex items-center gap-2 hover:bg-white/5 px-4 py-2 rounded-xl transition-all group active:scale-95">
                <svg class="text-white/40 group-hover:text-red-500 transition-colors" xmlns="http://www.w3.org/2000/svg" width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><circle cx="12" cy="12" r="10"></circle><line x1="12" y1="16" x2="12" y2="12"></line><line x1="12" y1="8" x2="12.01" y2="8"></line></svg>
                <span class="text-xs font-bold text-white/60 group-hover:text-white transition-colors">مزيد من المعلومات</span>
            </button>
            <div class="w-px h-4 bg-white/10 mx-1"></div>
            <button onclick="openMenu('main')" class="flex items-center gap-2 bg-red-600/10 hover:bg-red-600/20 border border-red-600/20 px-6 py-2 rounded-xl transition-all group shadow-inner active:scale-95">
                <svg class="text-red-500" xmlns="http://www.w3.org/2000/svg" width="18" height="18" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><line x1="3" y1="12" x2="21" y2="12"></line><line x1="3" y1="6" x2="21" y2="6"></line><line x1="3" y1="18" x2="21" y2="18"></line></svg>
                <span class="text-sm font-black text-white hover:text-red-500 transition-colors uppercase italic">قائمة</span>
            </button>
            <div class="w-px h-4 bg-white/10 mx-1"></div>
            <button onclick="openMenu('dev')" class="flex items-center gap-2 hover:bg-white/5 px-4 py-2 rounded-xl transition-all group active:scale-95">
                <span class="text-xs font-bold text-white/60 group-hover:text-white transition-colors">تواصل مع مطور</span>
                <svg class="text-white/40 group-hover:text-red-500 transition-colors" xmlns="http://www.w3.org/2000/svg" width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><path d="M21 15a2 2 0 0 1-2 2H7l-4 4V5a2 2 0 0 1 2-2h14a2 2 0 0 1 2 2z"></path></svg>
            </button>
        </div>
    </div>

    <!-- Main Content -->
    <div class="relative min-h-screen flex flex-col items-center justify-center z-10 px-4 text-center">
        <!-- Animated Logo -->
        <div class="mb-8 relative transform hover:scale-110 transition-transform duration-700 cursor-pointer">
            <div class="absolute inset-0 bg-red-600 blur-3xl opacity-20 animate-pulse"></div>
            <svg xmlns="http://www.w3.org/2000/svg" width="120" height="120" viewBox="0 0 24 24" fill="rgba(239, 68, 68, 0.2)" stroke="#ef4444" stroke-width="1" stroke-linecap="round" stroke-linejoin="round" class="drop-shadow-[0_0_30px_rgba(239,68,68,0.5)]">
                <polygon points="13 2 3 14 12 14 11 22 21 10 12 10 13 2"></polygon>
            </svg>
        </div>

        <!-- Headline -->
        <div class="mb-12">
            <h1 class="text-6xl md:text-8xl font-black tracking-tighter uppercase italic text-glow">
                Stream <span class="text-red-600">Starting</span>
            </h1>
            <p class="text-red-500/60 font-medium tracking-[0.5em] text-sm md:text-lg uppercase">
                Prepare for dominance
            </p>
        </div>

        <!-- Timer -->
        <div id="timer" class="text-7xl md:text-9xl font-black tabular-nums drop-shadow-[0_0_20px_rgba(255,255,255,0.2)]">
            05:00
        </div>
    </div>

    <!-- Footer Socials -->
    <div class="absolute bottom-12 left-0 right-0 flex flex-wrap items-center justify-center gap-8 md:gap-12 z-10">
        <a href="https://x.com/islem_za1" target="_blank" class="flex items-center gap-3 group decoration-none">
            <div class="p-2.5 border border-white/10 rounded-xl group-hover:border-red-500/50 group-hover:text-red-500 transition-all duration-300">
                <svg xmlns="http://www.w3.org/2000/svg" width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><path d="M22 4s-.7 2.1-2 3.4c1.6 10-9.4 17.3-18 11.6 2.2.1 4.4-.6 6-2C3 15.5.5 9.6 3 5c2.2 2.6 5.6 4.1 9 4-.9-4.2 4-6.6 7-3.8 1.1 0 3-1.2 3-1.2z"></path></svg>
            </div>
            <div class="flex flex-col items-start leading-tight">
                <span class="text-[10px] uppercase tracking-widest text-white/30 font-bold">Twitter</span>
                <span class="text-sm font-semibold tracking-wide text-white/90 group-hover:text-white transition-colors">islem_za1</span>
            </div>
        </a>
        <a href="https://www.instagram.com/islem_za1/" target="_blank" class="flex items-center gap-3 group decoration-none">
            <div class="p-2.5 border border-white/10 rounded-xl group-hover:border-red-500/50 group-hover:text-red-500 transition-all duration-300">
                <svg xmlns="http://www.w3.org/2000/svg" width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><rect x="2" y="2" width="20" height="20" rx="5" ry="5"></rect><path d="M16 11.37A4 4 0 1 1 12.63 8 4 4 0 0 1 16 11.37z"></path><line x1="17.5" y1="6.5" x2="17.51" y2="6.5"></line></svg>
            </div>
            <div class="flex flex-col items-start leading-tight">
                <span class="text-[10px] uppercase tracking-widest text-white/30 font-bold">Instagram</span>
                <span class="text-sm font-semibold tracking-wide text-white/90 group-hover:text-white transition-colors">islem_za1</span>
            </div>
        </a>
        <a href="https://www.youtube.com/@islemza" target="_blank" class="flex items-center gap-3 group decoration-none">
            <div class="p-2.5 border border-white/10 rounded-xl group-hover:border-red-500/50 group-hover:text-red-500 transition-all duration-300">
                <svg xmlns="http://www.w3.org/2000/svg" width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><path d="M22.54 6.42a2.78 2.78 0 0 0-1.94-2C18.88 4 12 4 12 4s-6.88 0-8.6.42a2.78 2.78 0 0 0-1.94 2C1 8.14 1 12 1 12s0 3.86.42 5.58a2.78 2.78 0 0 0 1.94 2c1.72.42 8.6.42 8.6.42s6.88 0 8.6-.42a2.78 2.78 0 0 0 1.94-2C23 15.86 23 12 23 12s0-3.86-.42-5.58z"></path><polygon points="9.75 15.02 15.5 12 9.75 8.98 9.75 15.02"></polygon></svg>
            </div>
            <div class="flex flex-col items-start leading-tight">
                <span class="text-[10px] uppercase tracking-widest text-white/30 font-bold">YouTube</span>
                <span class="text-sm font-semibold tracking-wide text-white/90 group-hover:text-white transition-colors">islem za</span>
            </div>
        </a>
    </div>

    <!-- Reset Button -->
    <button onclick="resetTimer()" title="Reset Timer" class="fixed bottom-6 right-6 z-50 bg-red-600/20 hover:bg-red-600 border border-red-600/40 text-white p-4 rounded-2xl shadow-2xl backdrop-blur-md transition-all duration-500 group active:scale-90">
        <svg xmlns="http://www.w3.org/2000/svg" width="24" height="24" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" class="group-hover:rotate-180 transition-transform duration-500"><path d="M3 12a9 9 0 1 0 9-9 9.75 9.75 0 0 0-6.74 2.74L3 8"></path><path d="M3 3v5h5"></path></svg>
    </button>

    <!-- Profile Edit Modal -->
    <div id="profile-modal" class="fixed inset-0 z-[100] hidden items-center justify-center p-4">
        <div class="absolute inset-0 bg-black/80 backdrop-blur-sm" onclick="closeProfileModal()"></div>
        <div class="relative w-full max-w-md bg-[#1a1a1a] border border-white/10 rounded-3xl p-8 shadow-2xl" onclick="event.stopPropagation()">
            <button onclick="closeProfileModal()" class="absolute top-6 right-6 text-white/40 hover:text-white transition-colors">
                <svg xmlns="http://www.w3.org/2000/svg" width="24" height="24" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><line x1="18" y1="6" x2="6" y2="18"></line><line x1="6" y1="6" x2="18" y2="18"></line></svg>
            </button>

            <h2 class="text-2xl font-black text-white mb-6 uppercase tracking-tight italic">
                Edit <span class="text-red-600">Profile</span>
            </h2>

            <form id="profile-form" class="space-y-6">
                <div class="space-y-2">
                    <label class="text-[10px] font-bold uppercase tracking-widest text-white/40">Display Name</label>
                    <div class="relative">
                        <svg class="absolute left-4 top-1/2 -translate-y-1/2 text-white/20" xmlns="http://www.w3.org/2000/svg" width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><path d="M20 21v-2a4 4 0 0 0-4-4H8a4 4 0 0 0-4 4v2"></path><circle cx="12" cy="7" r="4"></circle></svg>
                        <input id="edit-name" type="text" required placeholder="Your name" class="w-full bg-white/5 border border-white/10 rounded-xl py-3 pl-12 pr-4 text-white focus:outline-none focus:border-red-600 transition-colors">
                    </div>
                </div>

                <div class="space-y-2">
                    <label class="text-[10px] font-bold uppercase tracking-widest text-white/40">Photo URL</label>
                    <div class="flex gap-2">
                        <div class="relative flex-1">
                            <svg class="absolute left-4 top-1/2 -translate-y-1/2 text-white/20" xmlns="http://www.w3.org/2000/svg" width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><path d="M23 19a2 2 0 0 1-2 2H3a2 2 0 0 1-2-2V8a2 2 0 0 1 2-2h4l2-3h6l2 3h4a2 2 0 0 1 2 2z"></path><circle cx="12" cy="13" r="4"></circle></svg>
                            <input id="edit-photo" type="url" placeholder="https://..." class="w-full bg-white/5 border border-white/10 rounded-xl py-3 pl-12 pr-4 text-white focus:outline-none focus:border-red-600 transition-colors">
                        </div>
                        <button type="button" onclick="document.getElementById('file-picker').click()" class="bg-white/5 hover:bg-white/10 border border-white/10 px-4 rounded-xl text-white transition-colors flex items-center justify-center" title="Upload local image">
                            <svg xmlns="http://www.w3.org/2000/svg" width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><path d="M21 15v4a2 2 0 0 1-2 2H5a2 2 0 0 1-2-2v-4"></path><polyline points="17 8 12 3 7 8"></polyline><line x1="12" y1="3" x2="12" y2="15"></line></svg>
                        </button>
                        <input type="file" id="file-picker" accept="image/*" class="hidden">
                    </div>
                </div>

                <div class="flex flex-col gap-3 pt-4">
                    <button type="submit" id="save-btn" class="w-full bg-red-600 hover:bg-red-500 text-white font-bold py-4 rounded-xl flex items-center justify-center gap-2 transition-all active:scale-95 shadow-lg shadow-red-600/20">
                        Save Changes
                        <svg xmlns="http://www.w3.org/2000/svg" width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><polyline points="20 6 9 17 4 12"></polyline></svg>
                    </button>
                    <button type="button" onclick="signOutUser()" class="w-full bg-white/5 hover:bg-white/10 text-red-500 font-bold py-4 rounded-xl flex items-center justify-center gap-2 transition-all active:scale-95 border border-white/10">
                        Logout
                        <svg xmlns="http://www.w3.org/2000/svg" width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><path d="M9 21H5a2 2 0 0 1-2-2V5a2 2 0 0 1 2-2h4"></path><polyline points="16 17 21 12 16 7"></polyline><line x1="21" y1="12" x2="9" y2="12"></line></svg>
                    </button>
                </div>
            </form>
        </div>
    </div>

    <!-- Developer Contact Modal -->
    <div id="dev-modal" class="fixed inset-0 z-[100] hidden items-center justify-center p-4">
        <div class="absolute inset-0 bg-black/80 backdrop-blur-sm" onclick="closeDevModal()"></div>
        <div class="relative w-full max-w-sm bg-[#1a1a1a] border border-white/10 rounded-3xl p-8 shadow-2xl" onclick="event.stopPropagation()">
            <button onclick="closeDevModal()" class="absolute top-6 right-6 text-white/40 hover:text-white transition-colors">
                <svg xmlns="http://www.w3.org/2000/svg" width="24" height="24" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><line x1="18" y1="6" x2="6" y2="18"></line><line x1="6" y1="6" x2="18" y2="18"></line></svg>
            </button>

            <h2 class="text-xl font-black text-white mb-6 uppercase tracking-tight italic">
                Contact <span class="text-red-600">Developer</span>
            </h2>

            <div class="space-y-4">
                <a href="https://github.com/islemza1" target="_blank" class="flex items-center gap-4 bg-white/5 hover:bg-white/10 border border-white/10 p-4 rounded-2xl transition-all group active:scale-95">
                    <div class="p-2.5 bg-black rounded-xl text-white/60 group-hover:text-red-500 transition-colors">
                        <svg xmlns="http://www.w3.org/2000/svg" width="24" height="24" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><path d="M9 19c-5 1.5-5-2.5-7-3m14 6v-3.87a3.37 3.37 0 0 0-.94-2.61c3.14-.35 6.44-1.54 6.44-7A5.44 5.44 0 0 0 20 4.77 5.07 5.07 0 0 0 19.91 1S18.73.65 16 2.48a13.38 13.38 0 0 0-7 0C6.27.65 5.09 1 5.09 1A5.07 5.07 0 0 0 5 4.77a5.44 5.44 0 0 0-1.5 3.78c0 5.42 3.3 6.61 6.44 7A3.37 3.37 0 0 0 9 18.13V22"></path></svg>
                    </div>
                    <div class="flex flex-col">
                        <span class="text-xs font-bold text-white/40 uppercase tracking-widest leading-none mb-1">GitHub</span>
                        <span class="text-sm font-bold text-white">@islemza1</span>
                    </div>
                </a>

                <a href="mailto:islemchibne55@gmail.com" class="flex items-center gap-4 bg-white/5 hover:bg-white/10 border border-white/10 p-4 rounded-2xl transition-all group active:scale-95">
                    <div class="p-2.5 bg-black rounded-xl text-white/60 group-hover:text-red-500 transition-colors">
                        <svg xmlns="http://www.w3.org/2000/svg" width="24" height="24" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><path d="M4 4h16c1.1 0 2 .9 2 2v12c0 1.1-.9 2-2 2H4c-1.1 0-2-.9-2-2V6c0-1.1.9-2 2-2z"></path><polyline points="22,6 12,13 2,6"></polyline></svg>
                    </div>
                    <div class="flex flex-col">
                        <span class="text-xs font-bold text-white/40 uppercase tracking-widest leading-none mb-1">Email</span>
                        <span class="text-sm font-bold text-white">islemchibne55@gmail.com</span>
                    </div>
                </a>
            </div>

            <div class="mt-8 text-center">
                <p class="text-[10px] text-white/20 font-bold uppercase tracking-widest">Available for professional work</p>
            </div>
        </div>
    </div>

    <!-- Initialization and Logic Scripts -->
    <script type="module">
        import { initializeApp } from "https://www.gstatic.com/firebasejs/10.7.1/firebase-app.js";
        import { getAuth, GoogleAuthProvider, signInWithPopup, signOut, onAuthStateChanged, updateProfile } from "https://www.gstatic.com/firebasejs/10.7.1/firebase-auth.js";

        // Firebase Config from applet
        const firebaseConfig = {
            projectId: "credible-lantern-n5xj8",
            appId: "1:360784912764:web:98e8b5fa0b40c7859f04f9",
            apiKey: "AIzaSyBz32Bk_uD9uN5u5Zq5c905p6vBD9LE-cw",
            authDomain: "credible-lantern-n5xj8.firebaseapp.com"
        };

        const app = initializeApp(firebaseConfig);
        const auth = getAuth(app);
        const provider = new GoogleAuthProvider();

        // 1. Timer Logic
        let totalSeconds = 300;
        let countdownInterval;
        const timerDisplay = document.getElementById('timer');

        function updateTimer() {
            const mins = Math.floor(totalSeconds / 60);
            const secs = totalSeconds % 60;
            timerDisplay.textContent = `${mins.toString().padStart(2, '0')}:${secs.toString().padStart(2, '0')}`;
        }

        function startTimer() {
            if (countdownInterval) clearInterval(countdownInterval);
            countdownInterval = setInterval(() => {
                if (totalSeconds <= 0) {
                    clearInterval(countdownInterval);
                    timerDisplay.textContent = "00:00";
                    return;
                }
                totalSeconds--;
                updateTimer();
            }, 1000);
        }

        window.resetTimer = () => {
            totalSeconds = 300;
            updateTimer();
            startTimer();
        };

        // 2. Auth Interface
        const authGuest = document.getElementById('auth-guest');
        const authUser = document.getElementById('auth-user');
        const authLoading = document.getElementById('auth-loading');
        const userAvatar = document.getElementById('user-avatar');
        const userName = document.getElementById('user-name');
        
        const profileModal = document.getElementById('profile-modal');
        const editNameInput = document.getElementById('edit-name');
        const editPhotoInput = document.getElementById('edit-photo');
        const profileForm = document.getElementById('profile-form');
        const saveBtn = document.getElementById('save-btn');
        const filePicker = document.getElementById('file-picker');

        filePicker.onchange = (e) => {
            const file = e.target.files[0];
            if (file) {
                if (file.size > 1024 * 1024 * 2) { // 2MB limit
                    alert("Image too large. Please select a file smaller than 2MB.");
                    return;
                }
                const reader = new FileReader();
                reader.onload = (event) => {
                    editPhotoInput.value = event.target.result;
                    // Temporary preview if desired
                };
                reader.readAsDataURL(file);
            }
        };

        onAuthStateChanged(auth, (user) => {
            authLoading.classList.add('hidden');
            if (user) {
                authGuest.classList.add('hidden');
                authUser.classList.remove('hidden');
                userName.textContent = user.displayName;
                userAvatar.src = user.photoURL || 'https://www.gravatar.com/avatar/0000?d=mp&f=y';
                
                editNameInput.value = user.displayName || '';
                editPhotoInput.value = user.photoURL || '';
            } else {
                authGuest.classList.remove('hidden');
                authUser.classList.add('hidden');
            }
        });

        window.signIn = async () => {
            try {
                await signInWithPopup(auth, provider);
            } catch (error) {
                console.error("Sign in failed:", error);
            }
        };

        window.signOutUser = async () => {
            try {
                await signOut(auth);
                closeProfileModal();
            } catch (error) {
                console.error("Sign out failed:", error);
            }
        };

        window.openProfileModal = () => {
            profileModal.classList.add('modal-active');
        };

        window.closeProfileModal = () => {
            profileModal.classList.remove('modal-active');
        };

        window.openDevModal = () => {
            document.getElementById('dev-modal').classList.add('modal-active');
        };

        window.closeDevModal = () => {
            document.getElementById('dev-modal').classList.remove('modal-active');
        };

        window.openMenu = (type) => {
            if (type === 'dev') {
                openDevModal();
            } else if (type === 'info') {
                alert("Tiger Stream Overlay v1.0\nCreated for high-performance streamers.");
            } else {
                alert("Main Menu: Settings and customization coming soon.");
            }
        };

        profileForm.onsubmit = async (e) => {
            e.preventDefault();
            if (!auth.currentUser) return;
            
            saveBtn.textContent = "Updating...";
            saveBtn.disabled = true;

            try {
                await updateProfile(auth.currentUser, {
                    displayName: editNameInput.value,
                    photoURL: editPhotoInput.value
                });
                // Snapshot refresh manually
                userName.textContent = editNameInput.value;
                userAvatar.src = editPhotoInput.value || userAvatar.src;
                
                closeProfileModal();
            } catch (error) {
                console.error("Update failed:", error);
                alert("Failed to update profile.");
            } finally {
                saveBtn.innerHTML = 'Save Changes <svg xmlns="http://www.w3.org/2000/svg" width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><polyline points="20 6 9 17 4 12"></polyline></svg>';
                saveBtn.disabled = false;
            }
        };

        // 3. Background Embers
        function createEmbers() {
            const bgContainer = document.getElementById('bg-container');
            for (let i = 0; i < 40; i++) {
                const ember = document.createElement('div');
                ember.className = 'ember shadow-lg shadow-red-500/20';
                const size = Math.random() * 4 + 2;
                ember.style.width = `${size}px`;
                ember.style.height = `${size}px`;
                ember.style.left = `${Math.random() * 100}%`;
                ember.style.setProperty('--delay', `${Math.random() * 15}s`);
                ember.style.setProperty('--duration', `${Math.random() * 8 + 12}s`);
                bgContainer.appendChild(ember);
            }
        }

        // Init
        startTimer();
        createEmbers();
    </script>
</body>
</html>
