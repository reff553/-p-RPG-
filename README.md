<!DOCTYPE html>
<html lang="ja">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>ボカロPガチャ - Vocaloid Producer Gacha</title>
    <!-- Tailwind CSS -->
    <script src="https://cdn.tailwindcss.com"></script>
    <!-- Font Awesome (アイコン用) -->
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">
    <!-- Google Fonts: Inter & Noto Sans JP -->
    <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;600;800&family=Noto+Sans+JP:wght@400;700;900&display=swap" rel="stylesheet">

    <script>
        tailwind.config = {
            theme: {
                extend: {
                    fontFamily: {
                        sans: ['"Inter"', '"Noto Sans JP"', 'sans-serif'],
                    },
                    colors: {
                        miku: '#39C5BB',
                        mikuDark: '#26948c',
                        cyberDark: '#0f172a',
                        cyberCard: '#1e293b',
                    },
                    animation: {
                        'spin-slow': 'spin 4s linear infinite',
                        'pulse-fast': 'pulse 1s cubic-bezier(0.4, 0, 0.6, 1) infinite',
                        'float': 'float 3s ease-in-out infinite',
                    },
                    keyframes: {
                        float: {
                            '0%, 100%': { transform: 'translateY(0)' },
                            '50%': { transform: 'translateY(-10px)' },
                        }
                    }
                }
            }
        }
    </script>
    <style>
        body {
            background-color: #0b0f19;
            background-image:
                radial-gradient(at 0% 0%, rgba(57, 197, 187, 0.15) 0px, transparent 50%),
                radial-gradient(at 100% 100%, rgba(236, 72, 153, 0.15) 0px, transparent 50%);
            color: #f8fafc;
            overflow-x: hidden;
        }

        .creator-card {
            background: linear-gradient(145deg, rgba(30, 41, 59, 0.95), rgba(15, 23, 42, 0.98));
            border: 1px solid rgba(57, 197, 187, 0.35);
            box-shadow: 0 10px 30px -5px rgba(0, 0, 0, 0.5), 0 0 20px rgba(57, 197, 187, 0.12);
            transition: transform 0.2s ease, border-color 0.2s ease;
        }
        .creator-card:hover {
            border-color: rgba(57, 197, 187, 0.75);
        }

        @keyframes popIn {
            0% { opacity: 0; transform: scale(0.85) translateY(20px); }
            70% { transform: scale(1.02) translateY(-2px); }
            100% { opacity: 1; transform: scale(1) translateY(0); }
        }
        .animate-pop-in {
            animation: popIn 0.45s cubic-bezier(0.16, 1, 0.3, 1) forwards;
        }

        @keyframes slideUp {
            from { transform: translate(-50%, 100%); opacity: 0; }
            to { transform: translate(-50%, 0); opacity: 1; }
        }
        .toast-enter {
            animation: slideUp 0.3s ease-out forwards;
        }

        @keyframes shakeHit {
            0%, 100% { transform: translateX(0); }
            25% { transform: translateX(-8px); }
            75% { transform: translateX(8px); }
        }
        .animate-hit {
            animation: shakeHit 0.3s ease-in-out;
        }
    </style>
</head>
<body class="min-h-screen flex flex-col justify-between antialiased selection:bg-miku selection:text-slate-900">

    <!-- ヘッダー -->
    <header class="w-full border-b border-slate-800/80 bg-slate-900/60 backdrop-blur-md sticky top-0 z-30">
        <div class="max-w-5xl mx-auto px-4 py-3 flex flex-wrap items-center justify-between gap-2">
            <div class="flex items-center gap-2.5 cursor-pointer" onclick="switchMode('gacha')">
                <div class="w-9 h-9 rounded-xl bg-gradient-to-br from-miku to-teal-600 flex items-center justify-center shadow-lg shadow-miku/20">
                    <i class="fa-solid fa-compact-disc text-slate-900 text-lg animate-spin-slow"></i>
                </div>
                <div>
                    <h1 class="font-black text-base sm:text-xl tracking-tight bg-gradient-to-r from-white via-miku to-teal-200 bg-clip-text text-transparent">
                        ボカロPガチャ
                    </h1>
                    <p class="text-[10px] text-slate-400 hidden sm:block">VOCALOID PRODUCER GACHA & BATTLE</p>
                </div>
            </div>

            <!-- モード切り替えナビ -->
            <nav class="flex items-center gap-1.5 bg-slate-950/70 p-1 rounded-2xl border border-slate-800">
                <button id="nav-gacha" onclick="switchMode('gacha')" class="px-3 py-1.5 rounded-xl text-xs sm:text-sm font-black bg-miku text-slate-950 transition cursor-pointer">
                    ガチャ
                </button>
                <button id="nav-battle" onclick="switchMode('battle')" class="px-3 py-1.5 rounded-xl text-xs sm:text-sm font-black text-slate-300 hover:text-white transition cursor-pointer">
                    ストーリー編
                </button>
                <button id="nav-online" onclick="switchMode('online')" class="px-3 py-1.5 rounded-xl text-xs sm:text-sm font-black text-slate-300 hover:text-white transition cursor-pointer">
                    合言葉対戦
                </button>
            </nav>

            <div class="flex items-center gap-2">
                <!-- コイン表示 -->
                <div class="flex items-center gap-1.5 px-3 py-2 rounded-xl bg-amber-500/15 border border-amber-400/30 text-amber-300 text-xs sm:text-sm font-black">
                    <i class="fa-solid fa-coins text-amber-400"></i>
                    <span id="header-coins-badge">0</span>
                </div>
                <!-- 効果音トグルボタン -->
                <button id="btn-sound-toggle" onclick="toggleSound()" class="p-2.5 rounded-xl bg-slate-800 hover:bg-slate-700 border border-slate-700 text-miku hover:text-white transition active:scale-95 cursor-pointer" title="効果音のON/OFF">
                    <i id="sound-icon" class="fa-solid fa-volume-high"></i>
                </button>
                <!-- 図鑑ボタン -->
                <button onclick="openCollectionModal()" class="flex items-center gap-2 px-3 py-2 rounded-xl bg-slate-800 hover:bg-slate-700 border border-slate-700 text-xs sm:text-sm font-bold transition active:scale-95 cursor-pointer">
                    <i class="fa-solid fa-book-open text-miku"></i>
                    <span>図鑑</span>
                    <span id="header-collection-badge" class="bg-miku/20 text-miku text-xs px-2 py-0.5 rounded-full font-extrabold">0/0</span>
                </button>
                <!-- アプリ情報ボタン -->
                <button onclick="openInfoModal()" class="p-2.5 rounded-xl bg-slate-800 hover:bg-slate-700 border border-slate-700 text-slate-300 hover:text-white transition active:scale-95 cursor-pointer" title="アプリについて">
                    <i class="fa-solid fa-circle-info"></i>
                </button>
            </div>
        </div>
    </header>

    <!-- メインコンテンツ -->
    <main class="flex-grow flex flex-col items-center justify-center px-4 py-6 max-w-5xl mx-auto w-full relative">

        <!-- ガチャモードコンテナ -->
        <div id="gacha-mode-container" class="w-full flex flex-col items-center">
            <!-- 1. 初期トップ画面 (ガチャ筐体ビジュアル) -->
            <div id="top-view" class="w-full max-w-lg flex flex-col items-center text-center transition-all duration-300">
                <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-miku/10 border border-miku/30 text-miku text-xs font-bold mb-6">
                    <span class="w-2 h-2 rounded-full bg-miku animate-ping"></span>
                    <span>名曲とクリエイターに出会おう</span>
                </div>

                <!-- ガチャマシンSVGビジュアル -->
                <div class="relative w-60 h-60 sm:w-72 sm:h-72 mb-6 flex items-center justify-center animate-float">
                    <div class="absolute inset-0 bg-gradient-to-tr from-miku/20 via-pink-500/10 to-purple-500/20 rounded-full blur-2xl"></div>
                    <svg viewBox="0 0 240 240" class="w-full h-full drop-shadow-2xl relative z-10">
                        <rect x="45" y="150" width="150" height="70" rx="16" fill="#1e293b" stroke="#39C5BB" stroke-width="3"/>
                        <rect x="65" y="165" width="110" height="24" rx="6" fill="#0f172a"/>
                        <rect x="85" y="196" width="70" height="16" rx="8" fill="#020617" stroke="#475569" stroke-width="2"/>
                        <circle cx="120" cy="95" r="68" fill="rgba(57, 197, 187, 0.08)" stroke="#39C5BB" stroke-width="3"/>
                        <path d="M 75 65 A 55 55 0 0 1 130 40" fill="none" stroke="rgba(255,255,255,0.4)" stroke-width="4" stroke-linecap="round"/>
                        <g transform="translate(85, 85) rotate(-15)">
                            <circle cx="0" cy="0" r="16" fill="#ec4899"/>
                            <path d="M -16 0 A 16 16 0 0 0 16 0 Z" fill="#f8fafc"/>
                        </g>
                        <g transform="translate(135, 95) rotate(25)">
                            <circle cx="0" cy="0" r="18" fill="#f59e0b"/>
                            <path d="M -18 0 A 18 18 0 0 0 18 0 Z" fill="#f8fafc"/>
                        </g>
                        <g transform="translate(110, 118) rotate(5)">
                            <circle cx="0" cy="0" r="17" fill="#39C5BB"/>
                            <path d="M -17 0 A 17 17 0 0 0 17 0 Z" fill="#f8fafc"/>
                        </g>
                        <g transform="translate(145, 65) rotate(-40)">
                            <circle cx="0" cy="0" r="14" fill="#a855f7"/>
                            <path d="M -14 0 A 14 14 0 0 0 14 0 Z" fill="#f8fafc"/>
                        </g>
                        <text x="103" y="182" fill="#39C5BB" font-size="12" font-weight="bold" font-family="sans-serif">VOCALOID</text>
                        <circle cx="120" cy="177" r="9" fill="#39C5BB"/>
                        <rect x="117" y="168" width="6" height="18" rx="2" fill="#0f172a"/>
                    </svg>
                </div>

                <h2 class="text-2xl sm:text-3xl font-black mb-3 tracking-tight">
                    運命のボカロPを引き当てよう！
                </h2>
                <p class="text-slate-400 text-sm sm:text-base mb-6 max-w-md leading-relaxed">
                    レジェンドから注目のクリエイターまで全<span id="total-creators-text" class="text-white font-bold">56</span>組を収録。初回無料10連で仲間を集め、ストーリー編でコインを稼ごう！
                </p>
            </div>

            <!-- 2. 抽選演出ビュー -->
            <div id="animation-view" class="hidden w-full max-w-md flex flex-col items-center justify-center py-12 text-center">
                <div class="relative w-36 h-36 mb-6 flex items-center justify-center">
                    <div class="absolute inset-0 rounded-full border-4 border-t-miku border-r-pink-500 border-b-amber-400 border-l-purple-500 animate-spin"></div>
                    <div class="absolute inset-3 rounded-full border-4 border-dashed border-miku/50 animate-spin-slow"></div>
                    <div class="w-20 h-20 rounded-full bg-slate-800 flex items-center justify-center shadow-inner">
                        <i id="roulette-icon" class="fa-solid fa-music text-3xl text-miku animate-bounce"></i>
                    </div>
                </div>
                <p id="roulette-name" class="text-xl font-black tracking-wider text-white mb-2 h-8">
                    ？？？
                </p>
                <p class="text-xs text-miku font-bold tracking-widest uppercase animate-pulse">
                    NOW LOADING PRODUCER...
                </p>
            </div>

            <!-- 3. 結果表示ビュー -->
            <div id="result-view" class="hidden w-full flex flex-col items-center">
                <div id="single-result-container" class="w-full max-w-md"></div>
                <div id="multi-result-container" class="hidden w-full grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-4 mb-6"></div>

                <!-- シェア＆アクションバー -->
                <div class="w-full max-w-md flex flex-col sm:flex-row gap-3 mt-6">
                    <button onclick="shareOnX()" class="flex-1 py-3.5 px-5 rounded-2xl bg-black hover:bg-neutral-900 border border-slate-700 text-white font-bold flex items-center justify-center gap-2.5 shadow-lg transition active:scale-95 cursor-pointer">
                        <i class="fa-brands fa-x-twitter text-lg"></i>
                        <span>結果をXでポスト</span>
                    </button>
                    <button onclick="copyResultText()" class="py-3.5 px-4 rounded-2xl bg-slate-800 hover:bg-slate-700 border border-slate-700 text-slate-200 font-bold flex items-center justify-center gap-2 transition active:scale-95 cursor-pointer" title="結果をクリップボードにコピー">
                        <i class="fa-regular fa-copy"></i>
                        <span class="sm:hidden">結果をコピー</span>
                    </button>
                </div>
            </div>

            <!-- 初回無料10連バナー -->
            <div id="free-ten-banner" class="w-full max-w-md mt-4">
                <button onclick="pullFreeTenGacha()" class="w-full py-3.5 px-6 rounded-2xl bg-gradient-to-r from-amber-400 via-yellow-300 to-miku text-slate-950 font-black text-sm sm:text-base shadow-xl shadow-amber-400/25 flex items-center justify-center gap-2 transition transform hover:-translate-y-0.5 active:scale-95 cursor-pointer">
                    <i class="fa-solid fa-gift"></i>
                    <span>初回限定！無料10連ガチャを引く</span>
                </button>
            </div>

            <!-- ガチャ実行ボタンエリア -->
            <div id="gacha-controls" class="w-full max-w-md mt-4 flex flex-col sm:flex-row gap-3 z-20">
                <button id="btn-pull-1" onclick="pullGacha(1)" class="flex-1 py-4 px-5 rounded-2xl bg-gradient-to-r from-miku to-teal-400 hover:from-teal-300 hover:to-miku text-slate-950 font-black text-base sm:text-lg shadow-xl shadow-miku/25 flex flex-col items-center justify-center transition transform hover:-translate-y-0.5 active:scale-95 cursor-pointer">
                    <span class="flex items-center gap-2"><i class="fa-solid fa-play"></i>1回ガチャ</span>
                    <span class="text-xs font-extrabold opacity-85">100 コイン</span>
                </button>
                <button id="btn-pull-5" onclick="pullGacha(5)" class="flex-1 py-4 px-5 rounded-2xl bg-gradient-to-r from-pink-500 to-amber-500 hover:from-pink-400 hover:to-amber-400 text-white font-black text-base sm:text-lg shadow-xl shadow-pink-500/25 flex flex-col items-center justify-center transition transform hover:-translate-y-0.5 active:scale-95 cursor-pointer">
                    <span class="flex items-center gap-2"><i class="fa-solid fa-bolt"></i>5連ガチャ</span>
                    <span class="text-xs font-extrabold opacity-90">500 コイン</span>
                </button>
            </div>
        </div>

        <!-- ストーリーバトルモードコンテナ -->
        <div id="battle-mode-container" class="hidden w-full flex flex-col gap-5">
            <!-- ステージ選択＆デッキ編成ビュー -->
            <div id="stage-select-view" class="w-full flex flex-col gap-6">
                <div class="creator-card rounded-3xl p-5 flex flex-col sm:flex-row sm:items-center justify-between gap-4">
                    <div>
                        <span class="px-2.5 py-1 rounded-full bg-miku/15 border border-miku/30 text-miku text-[11px] font-black">
                            STORY BATTLE (ALL 20 STAGES)
                        </span>
                        <h2 class="text-xl sm:text-2xl font-black text-white mt-2">ストーリー編</h2>
                        <p class="text-xs sm:text-sm text-slate-400 mt-1">
                            ステージを順番にクリアしてコインを獲得しよう！手持ちカードはLv.50まで強化可能。
                        </p>
                    </div>
                    <div class="flex items-center gap-2">
                        <button onclick="openDeckModal()" class="px-4 py-2.5 rounded-2xl bg-slate-800 hover:bg-slate-700 border border-slate-600 text-xs sm:text-sm font-black text-miku flex items-center gap-2 transition cursor-pointer">
                            <i class="fa-solid fa-users-gear"></i>
                            <span>デッキ編成・強化</span>
                        </button>
                    </div>
                </div>

                <!-- 現在のデッキプレビュー（前衛2・後衛2） -->
                <div class="bg-slate-900/80 border border-slate-800 rounded-3xl p-4">
                    <div class="flex items-center justify-between mb-3">
                        <h3 class="text-xs sm:text-sm font-black text-slate-200 flex items-center gap-2">
                            <i class="fa-solid fa-shield-halved text-miku"></i>
                            <span>現在の編成デッキ（最大4枚：前衛2 / 後衛2）</span>
                        </h3>
                        <button onclick="autoEquipBestDeck()" class="text-xs font-bold text-amber-300 hover:text-amber-200 underline cursor-pointer">
                            おすすめ自動編成
                        </button>
                    </div>
                    <div id="deck-preview-grid" class="grid grid-cols-2 sm:grid-cols-4 gap-3"></div>
                </div>

                <!-- 全20ステージ一覧 -->
                <div id="stage-list-grid" class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-4 gap-3"></div>
            </div>

            <!-- 1画面ターン制バトルビュー -->
            <div id="battle-arena-view" class="hidden w-full flex flex-col gap-3">
                <div class="grid grid-cols-1 lg:grid-cols-3 gap-3 items-stretch">
                    <div class="lg:col-span-2 creator-card rounded-3xl p-4 flex flex-col items-center justify-center text-center">
                        <div class="flex items-center justify-between w-full mb-2">
                            <button onclick="exitBattleToStages()" class="px-3 py-1 rounded-xl bg-slate-800 hover:bg-slate-700 text-xs font-bold text-slate-300 cursor-pointer">
                                <i class="fa-solid fa-chevron-left mr-1"></i>撤退
                            </button>
                            <span id="battle-stage-label" class="text-xs font-black text-miku">Stage 1</span>
                            <span id="battle-turn-label" class="text-xs font-black text-amber-300">TURN 1</span>
                        </div>
                        <div id="enemy-units-container" class="w-full flex flex-wrap items-center justify-center gap-3 my-1"></div>
                    </div>

                    <!-- バトルログ（右上） -->
                    <div class="bg-slate-950/85 border border-slate-800 rounded-3xl p-3 flex flex-col justify-between min-h-[150px] max-h-[210px]">
                        <div class="text-[11px] font-black text-slate-400 mb-1.5 flex items-center gap-1.5">
                            <i class="fa-solid fa-scroll text-miku"></i>
                            <span>バトルログ</span>
                        </div>
                        <div id="battle-log-box" class="overflow-y-auto space-y-1 text-xs text-slate-200 flex-grow pr-1"></div>
                    </div>
                </div>

                <!-- 中段：前衛カード2枚（タップで技ポップアップ） -->
                <div class="bg-slate-900/80 border border-slate-800 rounded-3xl p-3">
                    <div class="flex items-center justify-between mb-2">
                        <span class="text-xs font-black text-miku flex items-center gap-1.5">
                            <i class="fa-solid fa-sword"></i>
                            <span>前衛（タップで技選択・ターン終了時MP+3回復）</span>
                        </span>
                        <span id="battle-phase-badge" class="text-[11px] font-black px-2.5 py-0.5 rounded-full bg-miku/20 text-miku">あなたのターン</span>
                    </div>
                    <div id="battle-front-grid" class="grid grid-cols-1 sm:grid-cols-2 gap-3"></div>
                </div>

                <!-- 下段：後衛カード2枚（タップで前衛と交代・ターン終了時HP回復） -->
                <div class="bg-slate-900/70 border border-slate-800/90 rounded-3xl p-3">
                    <div class="flex items-center justify-between mb-2">
                        <span class="text-xs font-black text-slate-300 flex items-center gap-1.5">
                            <i class="fa-solid fa-heart-pulse text-emerald-400"></i>
                            <span>後衛（タップで前衛と交代・ターン終了時HP回復）</span>
                        </span>
                    </div>
                    <div id="battle-back-grid" class="grid grid-cols-1 sm:grid-cols-2 gap-3"></div>
                </div>
            </div>
        </div>

        <!-- 合言葉オンライン対戦モードコンテナ -->
        <div id="online-mode-container" class="hidden w-full flex flex-col gap-5">
            <!-- ルーム作成・参加ロビー -->
            <div id="online-lobby-view" class="w-full max-w-2xl mx-auto flex flex-col gap-4">
                <div class="creator-card rounded-3xl p-5">
                    <div class="flex flex-wrap items-center justify-between gap-2 mb-2">
                        <span class="px-2.5 py-1 rounded-full bg-pink-500/15 border border-pink-400/30 text-pink-300 text-[11px] font-black">
                            ONLINE PASSWORD MATCH
                        </span>
                        <span id="online-status-pill" class="text-[11px] font-bold px-2.5 py-0.5 rounded-full bg-slate-800 text-slate-300">
                            待機中
                        </span>
                    </div>
                    <h2 class="text-xl sm:text-2xl font-black text-white">合言葉で遠くの人と対戦</h2>
                    <p class="text-xs sm:text-sm text-slate-400 mt-1 leading-relaxed">
                        同じ「合言葉（暗号）」を入力した相手とマッチングして、自分の編成デッキでターン制バトルを行えます。勝利するとコインを獲得できます！
                    </p>

                    <div class="mt-4 flex flex-col sm:flex-row gap-3">
                        <input id="passcode-input" type="text" maxlength="20" placeholder="合言葉を入力（例: MIKU39）"
                               class="flex-1 px-4 py-3 rounded-2xl bg-slate-950/90 border border-slate-700 focus:border-miku focus:outline-none text-white font-bold text-sm tracking-wider" />
                        <button onclick="createPasswordRoom()" class="px-4 py-3 rounded-2xl bg-gradient-to-r from-miku to-teal-400 hover:from-teal-300 hover:to-miku text-slate-950 font-black text-xs sm:text-sm transition cursor-pointer shrink-0">
                            <i class="fa-solid fa-door-open mr-1.5"></i>部屋を作る
                        </button>
                        <button onclick="joinPasswordRoom()" class="px-4 py-3 rounded-2xl bg-gradient-to-r from-pink-500 to-amber-500 hover:from-pink-400 hover:to-amber-400 text-white font-black text-xs sm:text-sm transition cursor-pointer shrink-0">
                            <i class="fa-solid fa-right-to-bracket mr-1.5"></i>合言葉で参加
                        </button>
                    </div>

                    <div class="mt-3 flex flex-wrap items-center justify-between gap-2 text-xs text-slate-400">
                        <span>※ 現在の編成デッキ（最大4枚）で対戦します</span>
                        <button onclick="openDeckModal()" class="text-miku hover:underline font-bold cursor-pointer">
                            デッキ編成・強化を開く
                        </button>
                    </div>
                </div>

                <!-- 待機中ルームカード -->
                <div id="online-waiting-card" class="hidden creator-card rounded-3xl p-5 text-center space-y-3">
                    <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-miku/15 text-miku text-xs font-black">
                        <i class="fa-solid fa-satellite-dish animate-pulse"></i>
                        <span>対戦相手を待っています...</span>
                    </div>
                    <p class="text-sm text-slate-200 font-bold">
                        合言葉：<span id="waiting-passcode-text" class="text-amber-300 text-base font-black tracking-widest"></span>
                    </p>
                    <p class="text-xs text-slate-400">
                        遠くの友達にこの合言葉を伝えて「合言葉で参加」を押してもらってください。
                    </p>
                    <div class="pt-2 flex justify-center gap-2">
                        <button onclick="simulateRemoteChallengerJoin()" class="px-3.5 py-2 rounded-xl bg-slate-800 hover:bg-slate-700 border border-slate-600 text-xs font-bold text-slate-200 cursor-pointer">
                            テスト：ダミー対戦相手を参加させる
                        </button>
                        <button onclick="leaveOnlineRoom()" class="px-3.5 py-2 rounded-xl bg-rose-950/60 hover:bg-rose-900 border border-rose-500/40 text-xs font-bold text-rose-300 cursor-pointer">
                            部屋を閉じる
                        </button>
                    </div>
                </div>
            </div>

            <!-- 合言葉オンライン対戦アリーナ -->
            <div id="online-arena-view" class="hidden w-full flex flex-col gap-3">
                <div class="grid grid-cols-1 lg:grid-cols-3 gap-3 items-stretch">
                    <div class="lg:col-span-2 creator-card rounded-3xl p-4 flex flex-col justify-between gap-2">
                        <div class="flex items-center justify-between w-full">
                            <button onclick="leaveOnlineRoom()" class="px-3 py-1 rounded-xl bg-slate-800 hover:bg-slate-700 text-xs font-bold text-slate-300 cursor-pointer">
                                <i class="fa-solid fa-right-from-bracket mr-1"></i>退出
                            </button>
                            <span id="online-room-badge" class="text-xs font-black text-amber-300">合言葉: ---</span>
                            <span id="online-turn-badge" class="text-xs font-black text-miku">TURN 1</span>
                        </div>

                        <div class="text-[11px] font-black text-rose-300 text-left mt-1">
                            <i class="fa-solid fa-user-shield mr-1"></i>相手チーム（<span id="opponent-name-label">対戦相手</span>）
                        </div>
                        <div id="online-enemy-front-grid" class="grid grid-cols-1 sm:grid-cols-2 gap-2"></div>
                        <div id="online-enemy-back-grid" class="grid grid-cols-2 gap-2 opacity-80"></div>
                    </div>

                    <!-- 対戦ログ -->
                    <div class="bg-slate-950/85 border border-slate-800 rounded-3xl p-3 flex flex-col justify-between min-h-[160px] max-h-[240px]">
                        <div class="text-[11px] font-black text-slate-400 mb-1.5 flex items-center gap-1.5">
                            <i class="fa-solid fa-tower-broadcast text-pink-400"></i>
                            <span>対戦ログ</span>
                        </div>
                        <div id="online-battle-log-box" class="overflow-y-auto space-y-1 text-xs text-slate-200 flex-grow pr-1"></div>
                    </div>
                </div>

                <!-- 自分の前衛（タップで技選択） -->
                <div class="bg-slate-900/80 border border-slate-800 rounded-3xl p-3">
                    <div class="flex items-center justify-between mb-2">
                        <span class="text-xs font-black text-miku flex items-center gap-1.5">
                            <i class="fa-solid fa-sword"></i>
                            <span>自分の前衛（タップで技選択・ターン終了時MP+3回復）</span>
                        </span>
                        <span id="online-phase-badge" class="text-[11px] font-black px-2.5 py-0.5 rounded-full bg-miku/20 text-miku">あなたのターン</span>
                    </div>
                    <div id="online-my-front-grid" class="grid grid-cols-1 sm:grid-cols-2 gap-3"></div>
                </div>

                <!-- 自分の後衛 -->
                <div class="bg-slate-900/70 border border-slate-800/90 rounded-3xl p-3">
                    <div class="flex items-center justify-between mb-2">
                        <span class="text-xs font-black text-slate-300 flex items-center gap-1.5">
                            <i class="fa-solid fa-heart-pulse text-emerald-400"></i>
                            <span>自分の後衛（タップで前衛と交代・ターン終了時HP回復）</span>
                        </span>
                    </div>
                    <div id="online-my-back-grid" class="grid grid-cols-1 sm:grid-cols-2 gap-3"></div>
                </div>
            </div>
        </div>

    </main>

    <!-- フッター -->
    <footer class="w-full border-t border-slate-800/60 py-4 px-4 text-center text-xs text-slate-500">
        <p>ボカロPガチャ - VOCALOID PRODUCER GACHA</p>
    </footer>

    <!-- 技選択ポップアップモーダル -->
    <div id="skill-popup-modal" class="fixed inset-0 z-50 hidden bg-slate-950/80 backdrop-blur-sm flex items-center justify-center p-4" onclick="if(event.target === this) closeSkillPopup()">
        <div id="skill-popup-content" class="bg-slate-900 border border-slate-700 rounded-3xl w-full max-w-md p-5 shadow-2xl animate-pop-in"></div>
    </div>

    <!-- デッキ編成＆Lv.50強化モーダル -->
    <div id="deck-modal" class="fixed inset-0 z-50 hidden bg-slate-950/85 backdrop-blur-sm flex items-center justify-center p-4">
        <div class="bg-slate-900 border border-slate-700 rounded-3xl w-full max-w-3xl max-h-[88vh] flex flex-col shadow-2xl overflow-hidden animate-pop-in">
            <div class="p-4 sm:p-5 border-b border-slate-800 flex items-center justify-between">
                <div>
                    <h3 class="text-lg sm:text-xl font-black text-white flex items-center gap-2">
                        <i class="fa-solid fa-users-gear text-miku"></i>
                        <span>デッキ編成・カード強化（上限 Lv.50）</span>
                    </h3>
                    <p class="text-xs text-slate-400 mt-0.5">コインを消費してレベルアップ！先頭2枚が前衛、後ろ2枚が後衛になります。</p>
                </div>
                <button onclick="closeDeckModal()" class="w-9 h-9 rounded-full bg-slate-800 hover:bg-slate-700 flex items-center justify-center text-slate-400 hover:text-white cursor-pointer">
                    <i class="fa-solid fa-xmark"></i>
                </button>
            </div>
            <div id="deck-modal-body" class="p-4 sm:p-5 overflow-y-auto space-y-4"></div>
        </div>
    </div>

    <!-- 図鑑モーダル -->
    <div id="collection-modal" class="fixed inset-0 z-50 hidden bg-slate-950/80 backdrop-blur-sm flex items-center justify-center p-4">
        <div class="bg-slate-900 border border-slate-700 rounded-3xl w-full max-w-3xl max-h-[85vh] flex flex-col shadow-2xl overflow-hidden animate-pop-in">
            <div class="p-5 border-b border-slate-800 flex items-center justify-between bg-slate-900/90">
                <div>
                    <h3 class="text-xl font-black flex items-center gap-2">
                        <i class="fa-solid fa-book-open text-miku"></i>
                        <span>ボカロP図鑑</span>
                    </h3>
                    <p class="text-xs text-slate-400 mt-0.5">これまでに引き当てたクリエイターのコレクション</p>
                </div>
                <button onclick="closeCollectionModal()" class="w-9 h-9 rounded-full bg-slate-800 hover:bg-slate-700 flex items-center justify-center text-slate-400 hover:text-white transition cursor-pointer">
                    <i class="fa-solid fa-xmark"></i>
                </button>
            </div>

            <div class="px-5 py-3 bg-slate-800/50 border-b border-slate-800 flex items-center justify-between gap-4">
                <div class="flex-grow">
                    <div class="flex justify-between text-xs font-bold mb-1.5">
                        <span class="text-slate-300">コンプリート率</span>
                        <span id="collection-progress-text" class="text-miku">0 / 56 (0%)</span>
                    </div>
                    <div class="w-full h-2.5 bg-slate-950 rounded-full overflow-hidden">
                        <div id="collection-progress-bar" class="h-full bg-gradient-to-r from-miku to-pink-500 transition-all duration-500" style="width: 0%"></div>
                    </div>
                </div>
                <button onclick="confirmResetCollection()" class="text-xs text-slate-500 hover:text-rose-400 underline shrink-0 transition cursor-pointer">
                    履歴リセット
                </button>
            </div>

            <div id="collection-grid" class="p-5 overflow-y-auto grid grid-cols-2 sm:grid-cols-3 md:grid-cols-4 gap-3"></div>
        </div>
    </div>

    <!-- 図鑑詳細カードモーダル -->
    <div id="detail-modal" class="fixed inset-0 z-50 hidden bg-slate-950/85 backdrop-blur-sm flex items-center justify-center p-4" onclick="if(event.target === this) closeDetailModal()">
        <div class="w-full max-w-md relative">
            <button onclick="closeDetailModal()" class="w-9 h-9 rounded-full bg-slate-800 hover:bg-slate-700 border border-slate-600 flex items-center justify-center text-white mb-3 ml-auto shadow-lg cursor-pointer">
                <i class="fa-solid fa-xmark"></i>
            </button>
            <div id="detail-card-container"></div>
        </div>
    </div>

    <!-- アプリ仕様モーダル -->
    <div id="info-modal" class="fixed inset-0 z-50 hidden bg-slate-950/80 backdrop-blur-sm flex items-center justify-center p-4">
        <div class="bg-slate-900 border border-slate-700 rounded-3xl w-full max-w-md p-6 shadow-2xl animate-pop-in">
            <div class="flex items-center justify-between mb-4">
                <h3 class="text-lg font-black flex items-center gap-2">
                    <i class="fa-solid fa-circle-info text-miku"></i>
                    <span>ボカロPガチャについて</span>
                </h3>
                <button onclick="closeInfoModal()" class="w-8 h-8 rounded-full bg-slate-800 hover:bg-slate-700 flex items-center justify-center text-slate-400 hover:text-white cursor-pointer">
                    <i class="fa-solid fa-xmark"></i>
                </button>
            </div>
            <div class="space-y-4 text-sm text-slate-300 leading-relaxed">
                <p>ボカロPガチャは、ガチャで集めたボカロPカードでデッキを組み、全20ステージのストーリーバトルに挑戦できるアプリです。</p>
                <div class="bg-slate-800/80 rounded-2xl p-4 border border-slate-700 space-y-2 text-xs">
                    <p class="flex items-center gap-2 text-slate-200 font-bold">
                        <i class="fa-solid fa-coins text-amber-400"></i>
                        <span>コイン＆Lv.50育成システム</span>
                    </p>
                    <p class="text-slate-400">初回10連は無料！バトル報酬のコインでガチャを引いたり、カードレベルを最大Lv.50まで強化できます。</p>
                </div>
            </div>
        </div>
    </div>

    <!-- カスタム確認ダイアログ -->
    <div id="confirm-modal" class="fixed inset-0 z-50 hidden bg-slate-950/80 backdrop-blur-sm flex items-center justify-center p-4">
        <div class="bg-slate-900 border border-slate-700 rounded-2xl w-full max-w-sm p-6 shadow-2xl text-center animate-pop-in">
            <div class="w-12 h-12 rounded-full bg-rose-500/20 text-rose-400 flex items-center justify-center mx-auto mb-4 text-xl">
                <i class="fa-solid fa-triangle-exclamation"></i>
            </div>
            <h4 class="text-lg font-bold text-white mb-2">セーブデータをリセットしますか？</h4>
            <p class="text-xs text-slate-400 mb-6">図鑑・コイン・カードレベル・ステージ進行状況がすべて初期化されます。</p>
            <div class="flex gap-3">
                <button onclick="closeConfirmModal()" class="flex-1 py-2.5 rounded-xl bg-slate-800 hover:bg-slate-700 text-slate-300 font-bold text-sm transition cursor-pointer">
                    キャンセル
                </button>
                <button onclick="executeResetCollection()" class="flex-1 py-2.5 rounded-xl bg-rose-600 hover:bg-rose-500 text-white font-bold text-sm transition cursor-pointer">
                    リセットする
                </button>
            </div>
        </div>
    </div>

    <!-- トースト通知 -->
    <div id="toast" class="fixed bottom-6 left-1/2 -translate-x-1/2 z-50 hidden bg-slate-800 border border-miku/50 text-white px-5 py-3 rounded-full shadow-2xl text-sm font-bold flex items-center gap-2.5">
        <i class="fa-solid fa-circle-check text-miku"></i>
        <span id="toast-message">コピーしました！</span>
    </div>

    <script>
        /**
         * 1. ボカロP マスターデータ
         */
        const CREATORS_MASTER = [
            {
                id: "p_025",
                name: "夏山よつぎ",
                color: "#2dd4bf",
                accent: "#0ea5e9",
                motif: "yotsugi",
                tag: "爽やかで透明感あふれるメロディと疾走感",
                youtube_query: "夏山よつぎ",
                niconico_query: "夏山よつぎ",
                twitter_handle: "seckarium",
                representative_songs: ["ころしちゃった", "ワンダードックパレード", "地球最後の音楽隊"]
            },
            {
                id: "p_026",
                name: "なきそ",
                color: "#1e1b4b",
                accent: "#f43f5e",
                motif: "nakiso",
                tag: "艶やかで切ない和風・ダークエレクトロ",
                youtube_query: "なきそ",
                niconico_query: "なきそ",
                twitter_handle: "7kiso_nakiso",
                representative_songs: ["ド屑", "今すぐ輪廻", "化けの花"]
            },
            {
                id: "p_027",
                name: "かいりきベア",
                color: "#6366f1",
                accent: "#a855f7",
                motif: "kairiki",
                tag: "中毒性抜群の高速ギターロック＆言葉遊び",
                youtube_query: "かいりきベア",
                niconico_query: "かいりきベア",
                twitter_handle: "kairiki_bear",
                representative_songs: ["ベノム", "ダーリンダンス", "バグ"]
            },
            {
                id: "p_028",
                name: "みきとP",
                color: "#14b8a6",
                accent: "#facc15",
                motif: "mikitop",
                tag: "心に響くメロディと多彩なジャンルの名手",
                youtube_query: "みきとP",
                niconico_query: "みきとP",
                twitter_handle: "mikito_p_",
                representative_songs: ["ロキ", "少女レイ", "いーあるふぁんくらぶ"]
            },
            {
                id: "p_024",
                name: "MARETU",
                color: "#dc2626",
                accent: "#09090b",
                motif: "maretu_knife",
                tag: "重厚なチップチューン×ヘヴィロック",
                youtube_query: "MARETU",
                niconico_query: "MARETU",
                twitter_handle: "maretu01",
                representative_songs: ["マインドブランド", "うみなおし", "コインロッカーベイビー"]
            },
            {
                id: "p_002",
                name: "ピノキオピー",
                color: "#ec4899",
                accent: "#39C5BB",
                motif: "aimaina_paint",
                tag: "独自の世界観 × 哲学とポップの融合",
                youtube_query: "ピノキオピー",
                niconico_query: "ピノキオピー",
                twitter_handle: "pinocchiop",
                representative_songs: ["神っぽいな", "ラヴィット", "転生林檎"]
            },
            {
                id: "p_029",
                name: "LonePi",
                color: "#6b21a8",
                accent: "#e2e8f0",
                motif: "lonepi",
                tag: "独特のリズム感とクセになるダークポップ",
                youtube_query: "LonePi",
                niconico_query: "LonePi",
                twitter_handle: "LonePi_",
                representative_songs: ["ハイドレンジア", "水死体は恋したい", "ゲンチアナ"]
            },
            {
                id: "p_030",
                name: "Yukopi",
                color: "#38bdf8",
                accent: "#fde047",
                motif: "yukopi",
                tag: "日常を切り取る脱力系シュールポップ",
                youtube_query: "Yukopi",
                niconico_query: "Yukopi",
                twitter_handle: "yukopipikku",
                representative_songs: ["強風オールバック", "寝起きヤシの木", "ブタサンダー"]
            },
            {
                id: "p_031",
                name: "Wotaku",
                color: "#18181b",
                accent: "#fde68a",
                motif: "wotaku",
                tag: "治安の悪さが特徴的",
                youtube_query: "Wotaku",
                niconico_query: "wotaku",
                twitter_handle: "wotaku_aaa",
                representative_songs: ["シャンティ", "ジェヘナ", "snozo feat初音ミク"]
            },
            {
                id: "p_032",
                name: "GYARI",
                color: "#3b82f6",
                accent: "#fef08a",
                motif: "gyari",
                tag: "圧倒的ジャズサウンドと個性派キャラクター",
                youtube_query: "GYARI",
                niconico_query: "GYARI",
                twitter_handle: "GYARI_",
                representative_songs: ["アカリがやってきたぞっ", "永遠にゲームで対戦したいキリタン", "何でも言うことを聞いてくれるアカネチャン"]
            },
            {
                id: "p_033",
                name: "Ayase",
                color: "#be185d",
                accent: "#38bdf8",
                motif: "ayase_portrait",
                tag: "洗練された都会的ビートとドラマチックな旋律",
                youtube_query: "Ayase ボカロ",
                niconico_query: "Ayase",
                twitter_handle: "Ayase_0404",
                representative_songs: ["夜撫でるメノウ", "幽霊東京", "シニカルナイトプラン"]
            },
            {
                id: "p_034",
                name: "n-buna",
                color: "#0284c7",
                accent: "#bae6fd",
                motif: "nbuna_train",
                tag: "夏と透明感を描き出す叙情派ギターロック",
                youtube_query: "n-buna",
                niconico_query: "n-buna",
                twitter_handle: "nabuna2",
                representative_songs: ["ウミユリ海底譚", "夜明けと蛍", "メリュー"]
            },
            {
                id: "p_035",
                name: "syudou",
                color: "#991b1b",
                accent: "#fca5a5",
                motif: "syudou",
                tag: "人間の本音に迫るダークでクセになるサウンド",
                youtube_query: "syudou",
                niconico_query: "syudou",
                twitter_handle: "tikandame",
                representative_songs: ["ビターチョコデコレーション", "コールボーイ", "キュートなカノジョ"]
            },
            {
                id: "p_036",
                name: "すりぃ",
                color: "#ea580c",
                accent: "#fde047",
                motif: "three",
                tag: "Aoooとしても活動",
                youtube_query: "すりぃ",
                niconico_query: "すりぃ",
                twitter_handle: "iii0303_8",
                representative_songs: ["テレキャスタービーボーイ", "エゴロック", "ラヴィ"]
            },
            {
                id: "p_038",
                name: "kikuo",
                color: "#7e22ce",
                accent: "#f43f5e",
                motif: "kikuo",
                tag: "幻想的でサイケデリックな唯一無二の音世界",
                youtube_query: "kikuo",
                niconico_query: "きくお",
                twitter_handle: "kikuo_sound",
                representative_songs: ["愛して愛して愛して", "ごめんね ごめんね", "君はできない子"]
            },
            {
                id: "p_039",
                name: "こんにちは谷田さん",
                color: "#b91c1c",
                accent: "#fef08a",
                motif: "tanita_collage",
                tag: "キタニタツヤのボカロ名義",
                youtube_query: "こんにちは谷田さん",
                niconico_query: "こんにちは谷田さん",
                twitter_handle: "hello_tanitasan",
                representative_songs: ["悪魔の踊り", "夢遊病者は彼岸にて", "エメラルド"]
            },
            {
                id: "p_040",
                name: "まらしぃ",
                color: "#ec4899",
                accent: "#ffffff",
                motif: "marasy",
                tag: "超絶技巧のピアノと心が躍る華やかなメロディ",
                youtube_query: "まらしぃ ボカロ",
                niconico_query: "まらしぃ",
                twitter_handle: "marasy8",
                representative_songs: ["アマツキツネ", "むげんのチケット", "新人類"]
            },
            {
                id: "p_041",
                name: "有機酸",
                color: "#0d9488",
                accent: "#cbd5e1",
                motif: "yukisan_watercolor",
                tag: "繊細で美しい電子音とエモーショナルな歌声",
                youtube_query: "有機酸",
                niconico_query: "有機酸",
                twitter_handle: "Yuki_Jouet",
                representative_songs: ["カトラリー", "quiet room", "lili."]
            },
            {
                id: "p_043",
                name: "羽生まゐご",
                color: "#9f1239",
                accent: "#fcd34d",
                motif: "hanyuu_girl",
                tag: "和楽器の音色と物語性が織りなす和風ロック",
                youtube_query: "羽生まゐご",
                niconico_query: "羽生まゐご",
                twitter_handle: "maigo_hanyuu",
                representative_songs: ["阿吽のビーツ", "ハレハレヤ", "懺悔参り"]
            },
            {
                id: "p_044",
                name: "ツミキ",
                color: "#059669",
                accent: "#f43f5e",
                motif: "tsumiki_face",
                tag: "AoooやNOMELON NOLEMONとしても活動",
                youtube_query: "ツミキ",
                niconico_query: "ツミキ",
                twitter_handle: "_23ki_",
                representative_songs: ["フォニィ", "カルチャ", "リコレクションエンドロウル"]
            },
            {
                id: "p_045",
                name: "てにをは",
                color: "#581c87",
                accent: "#f43f5e",
                motif: "teniwoha",
                tag: "小説家としても活動",
                youtube_query: "てにをは",
                niconico_query: "てにをは",
                twitter_handle: "edogawa_sampo",
                representative_songs: ["ヴィラン", "ザムザ", "オノマトペテン師"]
            },
            {
                id: "p_046",
                name: "柊キライ",
                color: "#6d28d9",
                accent: "#a3e635",
                motif: "hiiragi",
                tag: "不穏で中毒性の高いダーク・エレクトロ",
                youtube_query: "柊キライ",
                niconico_query: "柊キライ",
                twitter_handle: "Kirai_dark",
                representative_songs: ["オートファジー", "ボッカデラベリタ", "ラブカ？"]
            },
            {
                id: "p_047",
                name: "MIMI",
                color: "#38bdf8",
                accent: "#fbcfe8",
                motif: "mimi_bunny_dress",
                tag: "ピアノサウンドを主体とし、繊細な歌詞が特徴",
                youtube_query: "MIMI ボカロ",
                niconico_query: "MIMI",
                twitter_handle: "mimi_3mi",
                representative_songs: ["ハナタバ", "今はいいんだよ。", "くうになる"]
            },
            {
                id: "p_048",
                name: "john",
                color: "#f472b6",
                accent: "#38bdf8",
                motif: "john_rose_fox",
                tag: "シンガーソングライターのTOOBOEとしても活動",
                youtube_query: "john ボカロ",
                niconico_query: "john",
                twitter_handle: "casablancalanca",
                representative_songs: ["春嵐", "ヒガン", "宴"]
            },
            {
                id: "p_001",
                name: "DECO*27",
                color: "#39C5BB",
                accent: "#f43f5e",
                motif: "deco27_logo",
                tag: "王道ロック × 中毒性の高いメロディ",
                youtube_query: "DECO*27",
                niconico_query: "DECO*27",
                twitter_handle: "DECO27",
                representative_songs: ["ヴァンパイア", "乙女解剖", "モニタリング"]
            },
            {
                id: "p_003",
                name: "wowaka",
                color: "#64748b",
                accent: "#f8fafc",
                motif: "wowaka_girl",
                tag: "高速ギターロックの伝説・永遠の原点",
                youtube_query: "wowaka",
                niconico_query: "wowaka",
                twitter_handle: "wowaka",
                representative_songs: ["ローリンガール", "ワールズエンド・ダンスホール", "アンノウン・マザーグース"]
            },
            {
                id: "p_004",
                name: "ハチ (米津玄師)",
                color: "#10b981",
                accent: "#f59e0b",
                motif: "hachi_eye",
                tag: "米津玄師のボカロ名義",
                youtube_query: "ハチ ボカロ",
                niconico_query: "ハチ",
                twitter_handle: "hachi_08",
                representative_songs: ["砂の惑星", "ドーナツホール", "マトリョシカ"]
            },
            {
                id: "p_005",
                name: "Kanaria",
                color: "#f59e0b",
                accent: "#ef4444",
                motif: "kanaria_rose",
                tag: "ダークで艶やかなエレクトロスウィング",
                youtube_query: "Kanaria",
                niconico_query: "Kanaria",
                twitter_handle: "Kanaria390",
                representative_songs: ["KING", "酔いどれ知らず", "エンヴィーベイビー"]
            },
            {
                id: "p_006",
                name: "ryo (supercell)",
                color: "#ffffff",
                accent: "#09090b",
                motif: "ryo_handdrawn",
                tag: "初音ミク文化を築き上げた金字塔",
                youtube_query: "ryo supercell",
                niconico_query: "ryo",
                twitter_handle: "ryo_spcl",
                representative_songs: ["メルト", "ワールドイズマイン", "ODDS&ENDS"]
            },
            {
                id: "p_007",
                name: "いよわ",
                color: "#f472b6",
                accent: "#fde047",
                motif: "kyukurarin",
                tag: "不協和音と緻密なリズムの魔術師",
                youtube_query: "いよわ",
                niconico_query: "いよわ",
                twitter_handle: "igusuri_please",
                representative_songs: ["きゅうくらりん", "IMAWANOKIWA", "1000年生きてる"]
            },
            {
                id: "p_008",
                name: "稲葉曇",
                color: "#475569",
                accent: "#cbd5e1",
                motif: "lagtrain",
                tag: "モノクロの美学 × 切なく疾走するロック",
                youtube_query: "稲葉曇",
                niconico_query: "稲葉曇",
                twitter_handle: "inabakumori",
                representative_songs: ["ラグトレイン", "ロストアンブレラ", "リレイアウター"]
            },
            {
                id: "p_009",
                name: "じん",
                color: "#ef4444",
                accent: "#fca5a5",
                motif: "jin_boy",
                tag: "物語音楽の旗手・カゲロウプロジェクト",
                youtube_query: "じん ボカロ",
                niconico_query: "じん",
                twitter_handle: "jin_jin_suruyo",
                representative_songs: ["カゲロウデイズ", "夜咄ディセイブ", "サマータイムレコード"]
            },
            {
                id: "p_010",
                name: "Mitchie M",
                color: "#2dd4bf",
                accent: "#f472b6",
                motif: "mitchie_m_logo",
                tag: "神調教の代名詞・人間さながらの歌声",
                youtube_query: "Mitchie M",
                niconico_query: "Mitchie M",
                twitter_handle: "_MitchieM",
                representative_songs: ["FREELY TOMORROW", "ビバハピ", "アゲアゲアゲイン"]
            },
            {
                id: "p_011",
                name: "kemu",
                color: "#a855f7",
                accent: "#e879f9",
                motif: "kemu_portrait",
                tag: "超高速バンドサウンドと壮大なストーリー",
                youtube_query: "kemu ボカロ",
                niconico_query: "kemu",
                twitter_handle: "kemu8888",
                representative_songs: ["六兆年と一夜物語", "人生リセットボタン", "地球最後の告白を"]
            },
            {
                id: "p_012",
                name: "Neru",
                color: "#f97316",
                accent: "#fde047",
                motif: "guitar",
                tag: "鋭利なギターと感情を揺さぶる歌詞",
                youtube_query: "Neru ボカロ",
                niconico_query: "Neru",
                twitter_handle: "neru_sleep",
                representative_songs: ["ロストワンの号哭", "東京テディベア", "脱法ロック"]
            },
            {
                id: "p_013",
                name: "Giga",
                color: "#eab308",
                accent: "#ec4899",
                motif: "equalizer",
                tag: "重低音バキバキの最強クラブサウンド",
                youtube_query: "Giga ボカロ",
                niconico_query: "Giga",
                twitter_handle: "GigaMozuku",
                representative_songs: ["劣等上等", "ギガンティックO.T.N", "CH4NGE"]
            },
            {
                id: "p_014",
                name: "ナユタン星人",
                color: "#3b82f6",
                accent: "#38bdf8",
                motif: "nayutan_alien",
                tag: "地球を侵略しにきたボカロp",
                youtube_query: "ナユタン星人",
                niconico_query: "ナユタン星人",
                twitter_handle: "NayutalieN",
                representative_songs: ["太陽系デスコ", "ダンスロボットダンス", "エイリアンエイリアン"]
            },
            {
                id: "p_015",
                name: "原口沙輔",
                color: "#fb7185",
                accent: "#fef08a",
                motif: "synth",
                tag: "実験的ビートと新時代の衝撃サウンド",
                youtube_query: "原口沙輔",
                niconico_query: "原口沙輔",
                twitter_handle: "sasuke_maschine",
                representative_songs: ["人マニア", "イガク", "ミニ偏"]
            },
            {
                id: "p_016",
                name: "サツキ",
                color: "#e11d48",
                accent: "#38bdf8",
                motif: "satsuki_window",
                tag: "ボカロ史上最高の再生回数を叩き出した伝説のボカロp",
                youtube_query: "サツキ ボカロ",
                niconico_query: "サツキ",
                twitter_handle: "32ki_May",
                representative_songs: ["メズマライザー", "オブソミート", "CIRCUS PANIC!!!"]
            },
            {
                id: "p_017",
                name: "r-906",
                color: "#06b6d4",
                accent: "#a5f3fc",
                motif: "crescent",
                tag: "洗練されたドラムンベースと透明感",
                youtube_query: "r-906",
                niconico_query: "r-906",
                twitter_handle: "arukuremu",
                representative_songs: ["まにまに", "パノプティコン", "三日月ステップ"]
            },
            {
                id: "p_018",
                name: "柊マグネタイト",
                color: "#8b5cf6",
                accent: "#34d399",
                motif: "hiiragi_magne_kanji",
                tag: "怒涛の展開とハイスピードな音圧",
                youtube_query: "柊マグネタイト",
                niconico_query: "柊マグネタイト",
                twitter_handle: "hiiragi_magne",
                representative_songs: ["マーシャル・マキシマイザー", "リアライズ", "テトリス"]
            },
            {
                id: "p_019",
                name: "煮ル果実",
                color: "#d946ef",
                accent: "#facc15",
                motif: "niru_cube_stairs",
                tag: "妖艶でミステリアスな物語とリズム",
                youtube_query: "煮ル果実",
                niconico_query: "煮ル果実",
                twitter_handle: "vinegar_vinegar",
                representative_songs: ["ヲズワルド", "トラフィック・ジャム", "紗痲"]
            },
            {
                id: "p_020",
                name: "Orangestar",
                color: "#0ea5e9",
                accent: "#fde047",
                motif: "orangestar_girl",
                tag: "別名、蜜柑星P。登録者100万人越えの大物ボカロp",
                youtube_query: "Orangestar",
                niconico_query: "Orangestar",
                twitter_handle: "MikanseiP",
                representative_songs: ["アスノヨゾラ哨戒班", "DAYBREAK FRONTLINE", "Henceforth"]
            },
            {
                id: "p_021",
                name: "バルーン (須田景凪)",
                color: "#14b8a6",
                accent: "#99f6e4",
                motif: "balloon",
                tag: "切なさと鋭さが同居するギターロック",
                youtube_query: "バルーン ボカロ",
                niconico_query: "バルーン",
                twitter_handle: "balloon0120",
                representative_songs: ["シャルル", "雨とペトラ", "メーベル"]
            },
            {
                id: "p_022",
                name: "40mP",
                color: "#4ade80",
                accent: "#fef08a",
                motif: "pierrot",
                tag: "心に寄り添う王道ポップス・バラード",
                youtube_query: "40mP",
                niconico_query: "40mP",
                twitter_handle: "40mP",
                representative_songs: ["からくりピエロ", "恋愛裁判", "シリョクケンサ"]
            },
            {
                id: "p_023",
                name: "ぬゆり",
                color: "#6366f1",
                accent: "#c7d2fe",
                motif: "nulut_nekomimi",
                tag: "都会的でスタイリッシュなグルーヴ感",
                youtube_query: "ぬゆり",
                niconico_query: "ぬゆり",
                twitter_handle: "nulut",
                representative_songs: ["フラジール", "命ばっかり", "ロウワー"]
            },
            {
                id: "p_049",
                name: "深海オクト",
                color: "#7c3aed",
                accent: "#f472b6",
                motif: "shinkai_octo_glass",
                tag: "ダークなボカロを作るタコ、ゲーム制作もしている",
                youtube_query: "深海オクト",
                niconico_query: "深海オクト",
                twitter_handle: "shinkai_octo",
                representative_songs: ["カリカリヤ", "チョコレート・リリィ", "耽溺"]
            },
            {
                id: "p_050",
                name: "東京真中",
                color: "#2563eb",
                accent: "#c084fc",
                motif: "tokyo_manaka_dog",
                tag: "ボカコレ上位連続でランクイン。今大注目のボカロp。",
                youtube_query: "東京真中",
                niconico_query: "東京真中",
                twitter_handle: "tokyo_manaka",
                representative_songs: ["ブレインロット", "ドゥーマー", "フォーモ"]
            },
            {
                id: "p_051",
                name: "いのうつはSA",
                color: "#0f766e",
                accent: "#fde047",
                motif: "ino_utsuha",
                tag: "怪文書を得意とするSA系ボカロp",
                youtube_query: "いのうつはSA",
                niconico_query: "いのうつはSA",
                twitter_handle: "ino_utsuha",
                representative_songs: ["一億年恋してる", "忘れ物センターにまたね", "庭師のおはなしによると"]
            },
            {
                id: "p_052",
                name: "奏",
                color: "#e11d48",
                accent: "#38bdf8",
                motif: "kanade_doodle",
                tag: "映像まで手がける実写系ボカロp",
                youtube_query: "奏 ボカロ",
                niconico_query: "奏",
                twitter_handle: "kanade_vocalo",
                representative_songs: ["再現.leaper", "sch6ss", "ツァイトガイスト"]
            },
            {
                id: "p_053",
                name: "椎乃味醂",
                color: "#b45309",
                accent: "#f43f5e",
                motif: "shiina_mirin_glitch",
                tag: "DJとしても大きく活躍。音がイカつい。",
                youtube_query: "椎乃味醂",
                niconico_query: "椎乃味醂",
                twitter_handle: "sheena3no",
                representative_songs: ["知っちゃった", "死んでしまったんだ", "ハーモニー"]
            },
            {
                id: "p_054",
                name: "あばらや",
                color: "#4c1d95",
                accent: "#a3e635",
                motif: "abaraya_mask",
                tag: "CGまで手掛け、ボカコレで1位を獲る",
                youtube_query: "あばらや ボカロ",
                niconico_query: "あばらや",
                twitter_handle: "abaraya_p",
                representative_songs: ["花弁、またはそれにまつわる音声", "かなしばりに遭ったら", "星ときどき光"]
            },
            {
                id: "p_055",
                name: "藤原ハガネ",
                color: "#64748b",
                accent: "#f472b6",
                motif: "fujiwara_hagane",
                tag: "クトゥルフ神話系統のボカロ曲が人気",
                youtube_query: "藤原ハガネ",
                niconico_query: "藤原ハガネ",
                twitter_handle: "fujiwara_hagane",
                representative_songs: ["にゅー！支配者のキャロル", "ふぁんぶる！", "ルルブ"]
            },
            {
                id: "p_056",
                name: "音無あふ",
                color: "#ec4899",
                accent: "#f472b6",
                motif: "otonashi_afu",
                tag: "つよかわ音楽を作る女性ボカロp",
                youtube_query: "音無あふ",
                niconico_query: "音無あふ",
                twitter_handle: "AF_no_sound",
                representative_songs: ["偽中国語", "正しくなりたい♡", "シメ⭐︎パーフェクトナイト"]
            },
            {
                id: "p_057",
                name: "¿?shimon",
                color: "#b45309",
                accent: "#f59e0b",
                motif: "shimon_dark",
                tag: "97kidsのバンドとしても活動",
                youtube_query: "shimon ボカロ",
                niconico_query: "shimon",
                twitter_handle: "shimon_97kids",
                representative_songs: ["偽物人間40号", "虚無さん", "ノロ"]
            },
            {
                id: "p_058",
                name: "Azari",
                color: "#4338ca",
                accent: "#e11d48",
                motif: "azari_waves",
                tag: "タイトルが無い楽曲などミステリアスな雰囲気が特徴。謎に包まれているボカロp",
                youtube_query: "Azari ボカロ",
                niconico_query: "Azari",
                twitter_handle: "xxxAzari",
                representative_songs: ["Casino", "shadow shadow", "DNA"]
            }
        ];

        /**
         * 2. バトルカードデータ定義（Lv.50成長対応・技2種＆固有スキル1種）
         */
        const CUSTOM_BATTLE_DATA = {
            p_033: {
                hp: 150, atk: 40, def: 17, spd: 3,
                passive: { name: "リリースカットピアノ", desc: "攻撃時10%で3回連続攻撃", type: "triple_hit", chance: 10 },
                skills: [
                    { name: "幽霊東京", type: "buff_spd", value: 5, desc: "自身の回避率を+5%上げる" },
                    { name: "ラストリゾート", type: "attack", power: 50, desc: "敵単体に威力50の鋭い一撃" }
                ]
            },
            p_001: {
                hp: 165, atk: 45, def: 15, spd: 4,
                passive: { name: "毒林檎の誘惑", desc: "HP50%以下で攻撃力+15", type: "low_hp_atk", bonusAtk: 15 },
                skills: [
                    { name: "ヴァンパイア", type: "drain", power: 35, drainRatio: 0.4, desc: "威力35攻撃＆与ダメの40%回復" },
                    { name: "モニタリング", type: "aoe", power: 45, desc: "敵全体にムーワァで威力45の攻撃" }
                ]
            },
            p_040: {
                hp: 145, atk: 32, def: 22, spd: 8,
                passive: { name: "超絶技巧の指先", desc: "ターン開始時20%で回避率+4%", type: "turn_spd", chance: 20, spdGain: 4 },
                skills: [
                    { name: "アマツキツネ", type: "attack", power: 42, desc: "敵単体に威力42の旋律攻撃" },
                    { name: "むげんのチケット", type: "heal_def", heal: 45, defGain: 5, desc: "味方前衛を45回復＆防御+5" }
                ]
            },
            p_024: {
                hp: 175, atk: 50, def: 12, spd: 2,
                passive: { name: "うみなおし", desc: "全ステータス15%ダウンしHP半分の状態で蘇生する", type: "maretu_rebirth", downRatio: 0.15, hpRatio: 0.5 },
                skills: [
                    { name: "マインドブランド", type: "fixed_attack", fixedDamage: 55, desc: "「くたばれ雑魚め」55与える(単体)" },
                    { name: "ぴんく", mpCost: 4, type: "weaken_all_stats_pct", pct: 0.10, desc: "「残念！罰点！あっかんべ！」相手の全ステータスを10％ダウン（必要MP:4）" }
                ]
            },
            p_002: {
                hp: 160, atk: 42, def: 16, spd: 5,
                passive: { name: "アイマイナの微笑", desc: "毎ターン終了時にHP12回復", type: "regen", heal: 12 },
                skills: [
                    { name: "神っぽいな", type: "attack", power: 48, desc: "敵単体に威力48の一撃" },
                    { name: "転生林檎", type: "self_heal", heal: 60, desc: "自身のHPを60回復する" }
                ]
            },
            p_003: {
                hp: 155, atk: 48, def: 14, spd: 7,
                passive: { name: "高速ギターリフ", desc: "15%で2回連続攻撃", type: "double_hit", chance: 15 },
                skills: [
                    { name: "ローリンガール", type: "multi", power: 22, hits: 2, desc: "威力22の高速2連撃" },
                    { name: "アンノウン・マザーグース", type: "aoe", power: 42, desc: "敵全体に威力42の衝撃波" }
                ]
            },
            p_005: {
                hp: 150, atk: 46, def: 15, spd: 6,
                passive: { name: "YOU ARE KING", desc: "一度だけHP1残して生き残る", type: "endure_once" },
                skills: [
                    { name: "酔いどれ知らず", type: "drunk_fixed_attack", fixedDamage: 30, friendlyFireChance: 20, desc: "「泥泥　はられあられ」により30与えるが、20%の確率で味方に攻撃してしまう" },
                    { name: "Dec.", mpCost: 3, type: "aoe_dot_pct", pct: 0.03, turns: 4, desc: "「雨がやまないディセンバー」により毎ターン相手全体を3%削る（必要MP:3）" }
                ]
            },
            p_007: {
                hp: 148, atk: 44, def: 15, spd: 7,
                passive: { name: "ジャックポット", desc: "7分の1の確率で貰えるコインが5倍になる", type: "jackpot_coin", denom: 7, mult: 5 },
                skills: [
                    { name: "黄金数", type: "fixed_attack", fixedDamage: 36, desc: "「銃弾ひとつ飛んだ」により36与える" },
                    { name: "きゅうくらりん", mpCost: 2, type: "buff_self_def", defGain: 3, desc: "「あぁ、化石になっちまうよ」により自身の防御力+3（必要MP:2）" }
                ]
            },
            p_012: {
                hp: 156, atk: 46, def: 14, spd: 5,
                passive: { name: "再教育", desc: "「道徳なんて死んでしまえ」により20%の確率で味方に攻撃する", type: "reeducation_ff", chance: 20 },
                skills: [
                    { name: "ロストワンの号哭", type: "fixed_attack", fixedDamage: 30, desc: "「刃渡り数センチ」で30与える" },
                    { name: "脱法ロック", mpCost: 5, type: "buff_all_stats_pct", ratio: 0.20, desc: "「天国が呼んでいる」全ステータス+20%（必要MP:5）" }
                ]
            },
            p_015: {
                hp: 152, atk: 45, def: 15, spd: 6,
                passive: { name: "放送", desc: "「世のため」「画のため」「愛のため」により毎ターン前衛のMPを1ずつ回復", type: "front_mp_regen", mpGain: 1 },
                skills: [
                    { name: "人マニア", type: "fixed_attack", fixedDamage: 35, desc: "「つむじ刺す」35与える" },
                    { name: "イガク", mpCost: 3, type: "aoe_fixed", fixedDamage: 55, desc: "「愛・爆破テロ」により55与える（範囲攻撃・必要MP:3）" }
                ]
            },
            p_019: {
                hp: 154, atk: 45, def: 15, spd: 5,
                passive: { name: "ヲズワルド", desc: "永遠に死にたいから死ねないねによりHP1残して1回生き残る", type: "endure_once" },
                skills: [
                    { name: "キルマー", type: "fixed_attack", fixedDamage: 43, desc: "「断ち切るわベルベットロープ」により43与える" },
                    { name: "命辛辛", mpCost: 3, type: "self_heal", heal: 60, desc: "「晩 晩 晩 四苦八苦 煮詰まるハックルベリー」により60回復（必要MP:3）" }
                ]
            },
            p_035: {
                hp: 158, atk: 44, def: 15, spd: 5,
                passive: { name: "コールボーイ", desc: "毎ターン20%で酒を飲んで30回復し攻撃力+1、酔って30%で味方に20与える", type: "callboy_drunk", healChance: 20, heal: 30, atkGain: 1, ffChance: 30, ffDamage: 20 },
                skills: [
                    { name: "ビターチョコデコレーション", type: "aoe_fixed", fixedDamage: 30, desc: "回転攻撃により30与える（全体攻撃）" },
                    { name: "邪魔", mpCost: 1, type: "buff_spd", value: 5, desc: "「人目避けていこうぜ」回避率5%アップ（必要MP:1）" }
                ]
            },
            p_046: {
                hp: 155, atk: 46, def: 14, spd: 5,
                passive: { name: "エクストリームリームリームなディミヌエンド", desc: "前衛にいるとき、相手のHPを毎ターン1%下げる", type: "front_enemy_hp_drain_pct", pct: 0.01 },
                skills: [
                    { name: "オートファジー", type: "aoe_fixed", fixedDamage: 30, desc: "「脳髄から締め出したくてハロー」により30与える（範囲攻撃）" },
                    { name: "ボッカデラベリタ", mpCost: 3, type: "fixed_attack", fixedDamage: 80, desc: "「奈落の底へ」80与える（必要MP:3）" }
                ]
            },
            p_013: {
                hp: 170, atk: 49, def: 14, spd: 4,
                passive: { name: "重低音ブースト", desc: "15%で1.5倍クリティカル", type: "crit", chance: 15, mult: 1.5 },
                skills: [
                    { name: "劣等上等", type: "fixed_attack", fixedDamage: 48, desc: "「ご立派警鐘」で48与える" },
                    { name: "CH4NGE", mpCost: 1, consumeAllMp: true, type: "all_bet_boost", ratio: 0.80, desc: "「振り切り全BETだぜいイェイ⭐︎」によりMPを全て消費し自分のステータスが80%上がる" }
                ]
            },
            p_008: {
                hp: 156, atk: 44, def: 15, spd: 6,
                passive: { name: "ラグトレイン", desc: "分身しているため相手の攻撃が30%の確率で当たらない", type: "clone_evade", chance: 30 },
                skills: [
                    { name: "電気予報", type: "fixed_paralyze", fixedDamage: 30, paralyzeTurns: 4, desc: "「でんげきがはしる！」により相手に30与え、相手を麻痺状態(25%で攻撃不可)にする" },
                    { name: "レイニーブーツ", mpCost: 3, type: "weaken_atk_pct", pct: 0.10, desc: "「ジャンプ　ジャンプなんてできない」により相手の攻撃力−10％（必要MP:3）" }
                ]
            },
            p_049: {
                hp: 162, mp: 10, atk: 43, def: 18, spd: 5,
                passive: { name: "ビリー・ミリガン", desc: "10％の確率で乖離して攻撃を無効化", type: "dissociate_nullify", chance: 10 },
                skills: [
                    { name: "カリカリヤ", type: "aoe_fixed", fixedDamage: 30, desc: "「全部狩り狩りだ」30与える(範囲攻撃)" },
                    { name: "灰色の天井と胡乱な友人", mpCost: 3, type: "aoe_fixed", fixedDamage: 55, desc: "「ここから出ていけ」55与える(範囲攻撃・必要MP:3)" }
                ]
            },
            p_020: {
                hp: 158, mp: 12, atk: 44, def: 15, spd: 6,
                passive: { name: "回る空うさぎ", desc: "前衛にいるとき前衛のキャラを毎ターン5%ずつ回復", type: "front_regen_pct", pct: 0.05 },
                skills: [
                    { name: "時ノ雨、最終戦争", type: "aoe_fixed", fixedDamage: 42, desc: "「今日で世界は終わります」42ダメージ範囲攻撃" },
                    { name: "アスノヨゾラ哨戒班", mpCost: 7, type: "buff_party_all_stats_pct", ratio: 0.10, desc: "「世界は本当に綺麗だった」前衛後衛全ステータス10%アップ（必要MP:7）" }
                ]
            },
            p_047: {
                hp: 150, mp: 12, atk: 36, def: 18, spd: 7,
                passive: { name: "ハナタバ", desc: "前衛にいるとき毎ターン味方全員3ずつ回復", type: "front_party_heal_flat", heal: 3 },
                skills: [
                    { name: "Science", type: "restore_ally_mp", mpGain: 3, desc: "「存在証明見つけたい」味方を選んでMPを3回復させる" },
                    { name: "愛するように", mpCost: 1, type: "heal_pct", healRatio: 0.15, desc: "「心のどっかに絆創膏」自身のHPの15%回復（必要MP:1）" }
                ]
            },
            p_048: {
                hp: 158, mp: 10, atk: 46, def: 15, spd: 6,
                passive: { name: "サヨナラ天国または地獄", desc: "毎ターン2分の1の確率で全ステータス50%アップ、または50%ダウン", type: "coinflip_all_stats", ratio: 0.50 },
                skills: [
                    { name: "宴", type: "fixed_attack", fixedDamage: 78, desc: "「灰になる怒りをどうぞ」相手に単体で78与える" },
                    { name: "春嵐", mpCost: 3, type: "heal_pct", healRatio: 0.40, desc: "揺れるサイダーを飲んで自身のHPの40%回復（必要MP:3）" }
                ]
            },
            p_044: {
                hp: 154, mp: 12, atk: 46, def: 15, spd: 7,
                passive: { name: "フォニィ", desc: "10%の確率で造花の虚像で相手の攻撃を嘘にする(無効化)", type: "dissociate_nullify", chance: 10 },
                skills: [
                    { name: "アングレイデイズ", type: "fixed_attack", fixedDamage: 30, desc: "種も仕掛けも無い愛で、相手の防御力を無視して30与える(単体)" },
                    { name: "カルチャ", mpCost: 6, type: "weaken_atk_pct", pct: 0.25, desc: "「我楽多と化する警告」で相手の攻撃力を25%ダウン（必要MP:6）" }
                ]
            },
            p_039: {
                hp: 162, mp: 10, atk: 45, def: 15, spd: 6,
                passive: { name: "夢遊病者は此岸にて", desc: "同じ過ちを犯し続け、HPが5%減るが毎ターン攻撃力が5%上がる", type: "sleepwalker_trade", hpLossPct: 0.05, atkGainPct: 0.05 },
                skills: [
                    { name: "悪魔の踊り方", type: "aoe_fixed", fixedDamage: 38, desc: "「捨てちまえそんな命ならば」で38与える(範囲攻撃)" },
                    { name: "初夏、殺意は街を浸す病のように", mpCost: 3, type: "single_dot_pct", pct: 0.05, turns: 4, label: "夏に毒されて", desc: "夏に毒されて、相手のHPが5%ずつ下がる（必要MP:3）" }
                ]
            },
            p_014: {
                hp: 156, mp: 10, atk: 45, def: 15, spd: 6,
                passive: { name: "彗星ハネムーン", desc: "キラキラ光る流星群で、毎ターン5%ずつ攻撃力が上がる", type: "turn_atk_pct", pct: 0.05 },
                skills: [
                    { name: "エイリアンエイリアン", type: "aoe_fixed", fixedDamage: 48, desc: "「降り注ぐ無数の隕石」で48与える(範囲攻撃)" },
                    { name: "ロケットサイダー", mpCost: 2, type: "heal_front_flat", heal: 30, desc: "「サイダーがいいな」で前衛30回復（必要MP:2）" }
                ]
            },
            p_050: {
                hp: 164, mp: 10, atk: 45, def: 16, spd: 6,
                passive: { name: "ドゥーマー", desc: "HPが半分になると、夜の間に間に幻覚を見て全ステータス2倍になる。しかしHPが5%ずつ減っていく", type: "doomer_hallucination", mult: 2, drainPct: 0.05 },
                skills: [
                    { name: "ブレインロット", type: "decay_heal_pct", startRatio: 0.20, stepDown: 0.05, desc: "「糖なんて比じゃない」により、HPを20%回復するが、発動するほど回復量が5%ずつ減る" },
                    { name: "フォーモ", mpCost: 4, type: "aoe_fixed", fixedDamage: 50, desc: "同調圧力で、50与える(範囲攻撃・必要MP:4)" }
                ]
            },
            p_016: {
                hp: 160, mp: 14, atk: 45, def: 16, spd: 6,
                passive: { name: "オブソミート", desc: "暴飲暴食で、毎ターン10%ずつ自身を回復するがスピードが−1%ずつ下がる", type: "gluttony_regen_slow", healPct: 0.10, spdDown: 1 },
                skills: [
                    { name: "CIRCUS PANIC!!!", type: "buff_front_all_stats_pct", ratio: 0.15, desc: "ドタバタなサーカスで、前衛にいる味方全員、全ステータス15%アップ" },
                    { name: "メズマライザー", mpCost: 10, type: "fixed_brainwash", fixedDamage: 40, turns: 3, ffChance: 50, desc: "単体に40与え、洗脳効果で相手は味方を50%の確率で攻撃するようになる 洗脳効果は3ターン続く（必要MP:10）" }
                ]
            },
            p_004: {
                hp: 166, mp: 12, atk: 48, def: 15, spd: 5,
                passive: { name: "砂の惑星", desc: "前衛にいるとき、砂の惑星と化し、相手は3%ずつ体力が減る", type: "front_enemy_hp_drain_pct", pct: 0.03 },
                skills: [
                    { name: "結ンデ開イテ羅刹ト骸", type: "fixed_attack", fixedDamage: 60, desc: "結んで開いて相手に単体で60与える" },
                    { name: "マトリョシカ", mpCost: 8, type: "rewind_front_hp", desc: "「世界は逆さに回りだす」前衛にいる味方全員の体力を1ターン前に戻す（必要MP:8）" }
                ]
            },
            p_036: {
                hp: 156, mp: 10, atk: 46, def: 15, spd: 7,
                passive: { name: "カメレオン", desc: "毎ターン30％の確率で、相手の攻撃を真似する", type: "chameleon_mimic", chance: 30 },
                skills: [
                    { name: "エゴロック", type: "aoe_multi_fixed", damagePerHit: 10, hits: 3, desc: "乱れ打つ散乱銃により10×3与える(範囲攻撃)" },
                    { name: "ジャンキーナイトオーケストラ", mpCost: 1, consumeAllMp: true, type: "all_bet_doom", ratio: 0.80, doomTurns: 5, desc: "MP全て消費：全ステータスが80%上がるが、5ターン後必ず死ぬ" }
                ]
            },
            p_051: {
                hp: 148, atk: 41, def: 14, spd: 5,
                passive: { name: "お化けにあった日", desc: "死んだら、相手のHPを毎ターン3%ずつ削る", type: "on_death_dot_pct", pct: 0.03, turns: 99, label: "お化けにあった日" },
                skills: [
                    { name: "溺死して死ね", type: "multi_fixed", damagePerHit: 44, hits: 2, desc: "相手に44×2与える(単体攻撃)" },
                    { name: "忘れ物センターにまたね", mpCost: 4, type: "aoe_fixed", fixedDamage: 68, desc: "光のないまま轢き殺して68与える(範囲攻撃・必要MP:4)" }
                ]
            },
            p_054: {
                hp: 158, atk: 47, def: 14, spd: 5,
                passive: { name: "サ終", desc: "自分のターンが終了するごとに攻撃力+1", type: "turn_end_atk", atkGain: 1 },
                skills: [
                    { name: "花弁、それにまつわる音声", type: "recoil_attack", fixedDamage: 50, recoilDamage: 20, desc: "I see→全て外し爆死して相手に50与えるが自分にも20ダメージが入る" },
                    { name: "かなしばりに遭ったら", type: "stun_gamble", stunTurns: 2, selfStunChance: 50, desc: "相手を一体、2ターン行動不能にするが、自分も50%の確率で動けなくなる" }
                ]
            },
            p_055: {
                hp: 164, atk: 44, def: 16, spd: 6,
                passive: { name: "懺　懺　懺悔したってもうダメぽ", desc: "相手のHPが半分になると全ステータスが+10%アップ", type: "enemy_half_hp_all_up", ratio: 0.10 },
                skills: [
                    { name: "マンチキン", type: "enchant_fire", desc: "求ム：火属性付与(エンチャントファイア)で、攻撃すると相手が火傷状態(毎ターン1%削り)になる" },
                    { name: "ゲンムキョー", type: "fixed_attack", fixedDamage: 35, desc: "七天抜刀　宙を舞うで35与える" }
                ]
            },
            p_056: {
                hp: 152, atk: 38, def: 19, spd: 7,
                passive: { name: "シメパフェ", desc: "体力が10％以下になると一度だけ50%回復", type: "pinch_heal_once", thresholdRatio: 0.10, healRatio: 0.50 },
                skills: [
                    { name: "偽中国語", type: "heal_pct", healRatio: 0.10, desc: "授業試験同様全部睡眠によりHP10％回復" },
                    { name: "temp", type: "buff_front_def_pct", defPct: 0.03, desc: "◾️がいっぱいで前衛の防御力+3%" }
                ]
            },
            p_057: {
                hp: 166, atk: 48, def: 13, spd: 5,
                passive: { name: "あぁ、クソが", desc: "10％の確率でクリティカルヒット（攻撃力×1.5倍）", type: "crit", chance: 10, mult: 1.5 },
                skills: [
                    { name: "超限界バスター", type: "aoe_fixed", fixedDamage: 30, desc: "超限界バスターぶっぱ大爆破により30ダメージ範囲攻撃" },
                    { name: "堕落ちゃん", type: "self_heal", heal: 30, desc: "痛いの痛いの飛んでってよで、自身を30回復" }
                ]
            },
            p_053: {
                hp: 156, mp: 10, atk: 44, def: 15, spd: 6,
                passive: { name: "リズムアクセラレーション", desc: "12%の確率で2回連続攻撃", type: "double_hit", chance: 12 },
                skills: [
                    { name: "ハーモニー", type: "random_fixed", minDamage: 10, maxDamage: 80, desc: "「曖昧さを保ったまま」により10〜80ランダムで攻撃を与える" },
                    { name: "死んでしまったんだ", mpCost: 5, type: "seal_skill", sealTurns: 2, desc: "「事実は死んでしまったんだ」により相手のスキルを2ターン無効化する（必要MP:5）" }
                ]
            },
            p_026: {
                hp: 154, mp: 12, atk: 45, def: 15, spd: 6,
                passive: { name: "今すぐ輪廻", desc: "一度だけ全ステータスを10％上がった状態で自身を蘇生することができる", type: "revive_once", boostRatio: 0.10 },
                skills: [
                    { name: "みなごろし", type: "fixed_attack", fixedDamage: 40, desc: "「これにて君と終わりでして」により40与える" },
                    { name: "ド屑", mpCost: 8, type: "fixed_stun", fixedDamage: 30, stunTurns: 2, desc: "「黙って私に従って」により30与え、相手は2ターン行動不能になる（必要MP:8）" }
                ]
            },
            p_023: {
                hp: 156, mp: 10, atk: 45, def: 15, spd: 6,
                passive: { name: "ロウワー", desc: "味方が死ぬと1ターンのみ自身の攻撃力が1.5倍になる", type: "ally_death_atk_boost", mult: 1.5 },
                skills: [
                    { name: "フィクサー", type: "fixed_def_down", fixedDamage: 35, defDown: 1, desc: "「沈め 沈め」35与え、相手の防御力−1" },
                    { name: "されど空転", mpCost: 5, type: "debuff_immune", turns: 8, desc: "「奪わせないぜベイビー」でデバフを8ターン無効化（必要MP:5）" }
                ]
            },
            p_043: {
                hp: 162, mp: 10, atk: 43, def: 17, spd: 5,
                passive: { name: "阿吽のビーツ", desc: "「零になっちゃてざまぁないね」により自身のHPが0になると相手の防御力が−5になる", type: "on_death_def_down", defDown: 5 },
                skills: [
                    { name: "懺悔参り", type: "def_down_only", defDown: 3, desc: "「離さないで」相手の防御力を−3" },
                    { name: "ぼくのかみさま", mpCost: 3, type: "buff_self_def", defGain: 3, desc: "「僕はまた会いに行く」自身の防御力を+3（必要MP:3）" }
                ]
            },
            p_006: {
                hp: 158, mp: 10, atk: 44, def: 15, spd: 6,
                passive: { name: "ワールドイズマイン", desc: "「世界で1番お姫様」により毎ターン全ステータスが1%上がる", type: "turn_all_stats_pct", pct: 0.01 },
                skills: [
                    { name: "ブラック⭐︎ロックシューター", type: "fixed_attack", fixedDamage: 30, desc: "単体攻撃30与える" },
                    { name: "メルト", mpCost: 4, type: "single_dot_pct", pct: 0.03, turns: 4, desc: "「溶けてしまいそう」相手を毎ターン3%ずつ下げる（必要MP:4）" }
                ]
            },
            p_017: {
                hp: 154, mp: 10, atk: 45, def: 15, spd: 6,
                passive: { name: "プシ", desc: "「私の右手に触れないで」20%の確率で受けた攻撃を倍で返す", type: "counter_double", chance: 20 },
                skills: [
                    { name: "まにまに", type: "fixed_attack", fixedDamage: 30, desc: "弓で30与える(単体攻撃)" },
                    { name: "匙ノ咒", mpCost: 5, type: "rewind_front_hp", desc: "「ナカッタコトニナッテシマウ」前衛のHPを1ターン前に戻す（必要MP:5）" }
                ]
            },
            p_009: {
                hp: 162, mp: 12, atk: 45, def: 16, spd: 6,
                passive: { name: "アウターサイエンス", desc: "「次の次の次も嘲笑しよう」毎ターンHPが1%回復", type: "regen_pct", pct: 0.01 },
                skills: [
                    { name: "カゲロウデイズ", type: "fixed_attack", fixedDamage: 41, desc: "「君を轢きずって鳴き叫ぶ」41与える" },
                    { name: "アディショナルメモリー", mpCost: 7, type: "buff_all_stats_pct", ratio: 0.15, desc: "「贅沢な走馬灯」全ステータス15%アップ（必要MP:7）" }
                ]
            },
            p_031: {
                hp: 160, mp: 12, atk: 47, def: 15, spd: 5,
                passive: { name: "サクラメント", desc: "Errare humanum est→蓄積した罪(攻撃の回数分)攻撃力が5%上がる", type: "sin_stack_atk_pct", pct: 0.05 },
                skills: [
                    { name: "シャンティ", type: "fixed_attack", fixedDamage: 50, desc: "「こっちに付いてきな」→縦断で相手に50ダメージ(単体攻撃)" },
                    { name: "アフタースクール", mpCost: 8, type: "aoe_fixed", fixedDamage: 90, desc: "「儀式は終わりにしよう」相手に90ダメージ(範囲攻撃・必要MP:8)" }
                ]
            },
            p_058: {
                hp: 158, mp: 12, atk: 47, def: 15, spd: 6,
                passive: { name: "sell a friend", desc: "二人同時に倒さないと一度だけHPが1残る", type: "sell_a_friend_pair" },
                skills: [
                    { name: "Casino", type: "fixed_attack", fixedDamage: 78, desc: "楽園にBye Byeし、78ダメージ与える(単体)" },
                    { name: "Shadow Shadow", mpCost: 5, type: "fixed_acc_down", fixedDamage: 80, accDown: 8, desc: "笑顔で絆したら迷わずkillし相手の命中率を8%下げ、80与える(単体・必要MP:5)" }
                ]
            },
            p_045: {
                hp: 156, mp: 12, atk: 46, def: 15, spd: 6,
                passive: { name: "ヴィラン", desc: "HPが半分になったとき、後衛のどちらかの味方のHPと入れ替える", type: "villain_hp_swap" },
                skills: [
                    { name: "修羅薔薇", type: "fixed_attack", fixedDamage: 55, desc: "修羅場と化し、相手に55ダメージ" },
                    { name: "オノマトペテン師", mpCost: 3, type: "buff_all_stats_pct", ratio: 0.20, desc: "オノマトペで全ステータスが20%アップ（必要MP:3）" }
                ]
            }
        };

        function getBattleSpec(creator, level = 1) {
            const lv = Math.max(1, Math.min(50, Number(level) || 1));
            const growthMult = 1 + (lv - 1) * 0.06;

            let base;
            if (CUSTOM_BATTLE_DATA[creator.id]) {
                base = CUSTOM_BATTLE_DATA[creator.id];
            } else {
                const idx = CREATORS_MASTER.findIndex(c => c.id === creator.id);
                const arch = idx % 4;
                const s1 = creator.representative_songs[0] || "代表曲1";
                const s2 = creator.representative_songs[1] || "代表曲2";
                if (arch === 0) {
                    base = {
                        hp: 153, atk: 45, def: 14, spd: 5,
                        passive: { name: "オーバーロード", desc: "16%で1.45倍クリティカル", type: "crit", chance: 16, mult: 1.45 },
                        skills: [
                            { name: s1, type: "aoe", power: 40, desc: "敵全体に威力40のサウンド" },
                            { name: s2, type: "weaken_atk", power: 32, defDown: 5, desc: "威力32攻撃＆敵防御-5" }
                        ]
                    };
                } else if (arch === 1) {
                    base = {
                        hp: 158, atk: 42, def: 16, spd: 4,
                        passive: { name: "エモーショナル共鳴", desc: "HP50%以下で攻撃力+14", type: "low_hp_atk", bonusAtk: 14 },
                        skills: [
                            { name: s1, type: "drain", power: 36, drainRatio: 0.35, desc: "威力36攻撃＆与ダメ35%回復" },
                            { name: s2, type: "buff_atk", value: 10, desc: "自身の攻撃力を+10上げる" }
                        ]
                    };
                } else if (arch === 2) {
                    base = {
                        hp: 148, atk: 41, def: 14, spd: 5,
                        passive: { name: "リズムアクセラレーション", desc: "12%で2回連続攻撃", type: "double_hit", chance: 12 },
                        skills: [
                            { name: s1, type: "attack", power: 48, desc: "敵単体に威力48のメロディ攻撃" },
                            { name: s2, type: "buff_spd", value: 5, desc: "自身の回避率を+5%上げる" }
                        ]
                    };
                } else {
                    base = {
                        hp: 168, atk: 38, def: 19, spd: 3,
                        passive: { name: "鉄壁のハーモニー", desc: "毎ターン終了時にHP10回復", type: "regen", heal: 10 },
                        skills: [
                            { name: s1, type: "attack", power: 44, desc: "敵単体に威力44の重厚サウンド" },
                            { name: s2, type: "heal_def", heal: 42, defGain: 4, desc: "前衛を42回復＆防御+4" }
                        ]
                    };
                }
            }

            const baseMaxMp = base.mp || 10;
            const maxMp = baseMaxMp + Math.floor((lv - 1) / 5);

            return {
                level: lv,
                maxHp: Math.round(base.hp * growthMult),
                maxMp,
                atk: Math.round(base.atk * growthMult),
                def: Math.round(base.def * (1 + (lv - 1) * 0.045)),
                spd: Math.min(35, base.spd + Math.floor((lv - 1) / 5)),
                passive: base.passive,
                skills: base.skills.map((sk, idx) => ({
                    ...sk,
                    mpCost: idx === 1 ? (sk.consumeAllMp ? 1 : (sk.mpCost !== undefined ? sk.mpCost : 4)) : 0,
                    power: sk.power ? Math.round(sk.power * (1 + (lv - 1) * 0.04)) : 0,
                    heal: sk.heal ? Math.round(sk.heal * growthMult) : 0,
                    fixedDamage: sk.fixedDamage ? Math.round(sk.fixedDamage * (1 + (lv - 1) * 0.03)) : 0,
                    damagePerHit: sk.damagePerHit ? Math.round(sk.damagePerHit * (1 + (lv - 1) * 0.02)) : 0,
                    minDamage: sk.minDamage ? Math.round(sk.minDamage * (1 + (lv - 1) * 0.02)) : 0,
                    maxDamage: sk.maxDamage ? Math.round(sk.maxDamage * (1 + (lv - 1) * 0.02)) : 0,
                    recoilDamage: sk.recoilDamage ? Math.round(sk.recoilDamage * (1 + (lv - 1) * 0.02)) : 0
                }))
            };
        }

        function getLevelUpCost(currentLevel) {
            return 80 + (currentLevel - 1) * 35;
        }

        /**
         * 3. 全20ステージ定義（順番解放）
         */
        const STAGES_MASTER = Array.from({ length: 20 }, (_, i) => {
            const stageNum = i + 1;
            const isBoss = stageNum % 5 === 0;
            const enemyNames = [
                "ノイズスライム", "ビートゾンビ", "ストーンゴーレム", "シャドウゴースト", "クロックナイト",
                "マグマゴーレム", "カオスドラゴネット", "ディストーションコア", "グリッチファントム", "魔王ディストーション"
            ];
            const baseName = enemyNames[i % enemyNames.length];
            const title = isBoss
                ? (stageNum === 20 ? `電脳世界の頂（最終決戦）` : `Stage ${stageNum}：${baseName}襲来`)
                : `Stage ${stageNum}：${baseName}エリア`;

            const enemies = [{
                name: isBoss ? `【BOSS】${baseName}` : baseName,
                maxHp: Math.round(130 + stageNum * 45 + (isBoss ? 120 : 0)),
                atk: Math.round(28 + stageNum * 6 + (isBoss ? 12 : 0)),
                def: Math.round(4 + stageNum * 2.2 + (isBoss ? 8 : 0)),
                spd: Math.min(22, 2 + Math.floor(stageNum * 0.8))
            }];

            if (stageNum >= 2 && !isBoss) {
                enemies.push({
                    name: `ミニ${baseName}`,
                    maxHp: Math.round(95 + stageNum * 30),
                    atk: Math.round(22 + stageNum * 5),
                    def: Math.round(3 + stageNum * 1.5),
                    spd: Math.min(20, 3 + Math.floor(stageNum * 0.6))
                });
            }

            return {
                stage: stageNum,
                title,
                firstReward: 150 + stageNum * 40 + (isBoss ? 150 : 0),
                repeatReward: 60 + stageNum * 15,
                consolationReward: 20 + stageNum * 5,
                enemies
            };
        });

        // アプリ状態管理
        const STORAGE_KEY = 'vocaloid_p_gacha_collection_v2';
        let collectedIds = new Set();
        let cardLevels = {};
        let deckIds = [];
        let coins = 0;
        let hasUsedFreeTen = false;
        let clearedStages = new Set();
        let recentDrawnIds = [];
        let currentResults = [];
        let isAnimating = false;
        let currentMode = 'gacha';
        let soundEnabled = true;
        let audioCtx = null;

        /**
         * Web Audio API 効果音エンジン
         */
        function getAudioContext() {
            if (!audioCtx && (window.AudioContext || window.webkitAudioContext)) {
                const AudioContextClass = window.AudioContext || window.webkitAudioContext;
                audioCtx = new AudioContextClass();
            }
            if (audioCtx && audioCtx.state === 'suspended') {
                audioCtx.resume().catch(() => {});
            }
            return audioCtx;
        }

        function toggleSound() {
            soundEnabled = !soundEnabled;
            const icon = document.getElementById('sound-icon');
            const btn = document.getElementById('btn-sound-toggle');
            if (icon) {
                icon.className = soundEnabled ? 'fa-solid fa-volume-high' : 'fa-solid fa-volume-xmark';
            }
            if (btn) {
                btn.classList.toggle('text-miku', soundEnabled);
                btn.classList.toggle('text-slate-500', !soundEnabled);
            }
            if (soundEnabled) {
                playSfx('click');
                showToast('効果音をONにしました');
            } else {
                showToast('効果音をOFFにしました');
            }
        }

        function playTone(freq, endFreq, duration, type = 'sine', gainPeak = 0.12, delay = 0) {
            if (!soundEnabled) return;
            try {
                const ctx = getAudioContext();
                if (!ctx) return;

                const startTime = ctx.currentTime + delay;
                const osc = ctx.createOscillator();
                const gain = ctx.createGain();

                osc.type = type;
                osc.frequency.setValueAtTime(freq, startTime);
                if (endFreq !== null && endFreq !== freq) {
                    osc.frequency.exponentialRampToValueAtTime(Math.max(20, endFreq), startTime + duration);
                }

                gain.gain.setValueAtTime(0.0001, startTime);
                gain.gain.linearRampToValueAtTime(gainPeak, startTime + 0.012);
                gain.gain.exponentialRampToValueAtTime(0.0001, startTime + duration);

                osc.connect(gain);
                gain.connect(ctx.destination);

                osc.start(startTime);
                osc.stop(startTime + duration + 0.02);
            } catch (e) {}
        }

        function playSfx(kind) {
            if (!soundEnabled) return;
            switch (kind) {
                case 'click':
                    playTone(760, 980, 0.06, 'sine', 0.08, 0);
                    break;
                case 'tick':
                    playTone(540, 620, 0.035, 'triangle', 0.05, 0);
                    break;
                case 'gacha_start':
                    playTone(330, 520, 0.14, 'triangle', 0.11, 0);
                    playTone(440, 660, 0.16, 'triangle', 0.11, 0.09);
                    break;
                case 'gacha_reveal':
                    playTone(587.33, 587.33, 0.12, 'triangle', 0.12, 0);
                    playTone(880, 880, 0.22, 'sine', 0.13, 0.08);
                    playTone(1174.66, 1174.66, 0.28, 'sine', 0.11, 0.16);
                    break;
                case 'skill':
                    playTone(420, 860, 0.16, 'sawtooth', 0.08, 0);
                    playTone(640, 1080, 0.18, 'triangle', 0.1, 0.06);
                    break;
                case 'hit':
                    playTone(155, 42, 0.11, 'triangle', 0.28, 0);
                    playTone(95, 28, 0.14, 'sine', 0.26, 0.005);
                    playTone(1680, 260, 0.045, 'square', 0.14, 0);
                    break;
                case 'heal':
                    playTone(523.25, 659.25, 0.14, 'sine', 0.1, 0);
                    playTone(659.25, 783.99, 0.18, 'sine', 0.1, 0.1);
                    playTone(783.99, 1046.5, 0.22, 'sine', 0.11, 0.2);
                    break;
                case 'dodge':
                    playTone(680, 1120, 0.11, 'sine', 0.08, 0);
                    break;
                case 'levelup':
                    playTone(523.25, 523.25, 0.1, 'triangle', 0.11, 0);
                    playTone(659.25, 659.25, 0.1, 'triangle', 0.11, 0.09);
                    playTone(783.99, 783.99, 0.1, 'triangle', 0.11, 0.18);
                    playTone(1046.5, 1046.5, 0.28, 'triangle', 0.13, 0.27);
                    break;
                case 'victory':
                    playTone(523.25, 523.25, 0.12, 'triangle', 0.12, 0);
                    playTone(659.25, 659.25, 0.12, 'triangle', 0.12, 0.11);
                    playTone(783.99, 783.99, 0.12, 'triangle', 0.12, 0.22);
                    playTone(1046.5, 1046.5, 0.35, 'triangle', 0.14, 0.34);
                    break;
                case 'defeat':
                    playTone(392.0, 349.23, 0.18, 'sawtooth', 0.09, 0);
                    playTone(349.23, 293.66, 0.2, 'sawtooth', 0.09, 0.17);
                    playTone(261.63, 196.0, 0.32, 'sawtooth', 0.1, 0.35);
                    break;
            }
        }

        // バトル状態
        let battleState = null;

        // 合言葉オンライン対戦状態
        const ONLINE_CHANNEL_PREFIX = 'vocaloid_p_gacha_room_v1_';
        let onlineChannel = null;
        let onlineState = null;
        let onlinePollTimer = null;

        window.onload = function() {
            loadCollection();
            document.getElementById('total-creators-text').textContent = CREATORS_MASTER.length;
            updateCollectionUI();
            updateEconomyUI();
            renderStageSelect();
        };

        function loadCollection() {
            try {
                const saved = localStorage.getItem(STORAGE_KEY);
                if (saved) {
                    const parsed = JSON.parse(saved);
                    if (Array.isArray(parsed)) {
                        collectedIds = new Set(parsed);
                    } else if (parsed && typeof parsed === 'object') {
                        collectedIds = new Set(parsed.collected || []);
                        cardLevels = parsed.cardLevels || {};
                        deckIds = Array.isArray(parsed.deckIds) ? parsed.deckIds.filter(id => collectedIds.has(id)).slice(0, 4) : [];
                        coins = Number(parsed.coins) || 0;
                        hasUsedFreeTen = collectedIds.size > 0 ? Boolean(parsed.hasUsedFreeTen) : false;
                        clearedStages = new Set(parsed.clearedStages || []);
                    }
                }
            } catch (e) {
                console.warn('LocalStorageの読み込みをスキップしました:', e);
            }
            collectedIds.forEach(id => {
                if (!cardLevels[id]) cardLevels[id] = 1;
            });
            ensureDeckValid();
        }

        function saveCollection() {
            try {
                localStorage.setItem(STORAGE_KEY, JSON.stringify({
                    collected: [...collectedIds],
                    cardLevels,
                    deckIds,
                    coins,
                    hasUsedFreeTen,
                    clearedStages: [...clearedStages]
                }));
            } catch (e) {
                console.warn('LocalStorageへの保存をスキップしました:', e);
            }
            updateCollectionUI();
            updateEconomyUI();
            renderStageSelect();
        }

        function ensureDeckValid() {
            deckIds = deckIds.filter(id => collectedIds.has(id)).slice(0, 4);
            if (deckIds.length === 0 && collectedIds.size > 0) {
                deckIds = [...collectedIds].slice(0, 4);
            }
        }

        function autoEquipBestDeck() {
            const owned = [...collectedIds];
            if (owned.length === 0) {
                showToast('まずはガチャでボカロPを獲得しましょう！');
                return;
            }
            const sorted = owned.sort((a, b) => {
                const ca = CREATORS_MASTER.find(c => c.id === a);
                const cb = CREATORS_MASTER.find(c => c.id === b);
                const sa = getBattleSpec(ca, cardLevels[a] || 1);
                const sb = getBattleSpec(cb, cardLevels[b] || 1);
                return (sb.maxHp + sb.atk * 2) - (sa.maxHp + sa.atk * 2);
            });
            deckIds = sorted.slice(0, 4);
            saveCollection();
            renderStageSelect();
            showToast('おすすめデッキを編成しました！');
        }

        function updateEconomyUI() {
            const badge = document.getElementById('header-coins-badge');
            if (badge) badge.textContent = coins.toLocaleString();

            const freeBanner = document.getElementById('free-ten-banner');
            if (freeBanner) {
                if (!hasUsedFreeTen || collectedIds.size === 0) {
                    hasUsedFreeTen = false;
                    freeBanner.classList.remove('hidden');
                } else {
                    freeBanner.classList.add('hidden');
                }
            }

            const btn1 = document.getElementById('btn-pull-1');
            const btn5 = document.getElementById('btn-pull-5');
            if (btn1) btn1.classList.toggle('opacity-45', coins < 100);
            if (btn5) btn5.classList.toggle('opacity-45', coins < 500);
        }

        function switchMode(mode) {
            if (isAnimating) return;
            playSfx('click');
            currentMode = mode;
            const navGacha = document.getElementById('nav-gacha');
            const navBattle = document.getElementById('nav-battle');
            const navOnline = document.getElementById('nav-online');
            const gachaBox = document.getElementById('gacha-mode-container');
            const battleBox = document.getElementById('battle-mode-container');
            const onlineBox = document.getElementById('online-mode-container');

            const activeCls = "px-3 py-1.5 rounded-xl text-xs sm:text-sm font-black bg-miku text-slate-950 transition cursor-pointer";
            const idleCls = "px-3 py-1.5 rounded-xl text-xs sm:text-sm font-black text-slate-300 hover:text-white transition cursor-pointer";

            navGacha.className = mode === 'gacha' ? activeCls : idleCls;
            navBattle.className = mode === 'battle' ? activeCls : idleCls;
            navOnline.className = mode === 'online' ? activeCls : idleCls;

            gachaBox.classList.toggle('hidden', mode !== 'gacha');
            battleBox.classList.toggle('hidden', mode !== 'battle');
            onlineBox.classList.toggle('hidden', mode !== 'online');

            if (mode === 'battle') {
                ensureDeckValid();
                renderStageSelect();
            } else if (mode === 'online') {
                ensureDeckValid();
                renderOnlineLobby();
            } else {
                updateEconomyUI();
            }
        }

        /**
         * ボカロPごとのオリジナルモチーフイラスト（SVG）生成関数
         */
        function generateCreatorIllustration(creator, sizeClass = "w-24 h-24 sm:w-28 sm:h-28") {
            const c = creator.color;
            const a = creator.accent;
            let artwork = '';

            switch (creator.motif) {
                case 'azari_waves':
                    artwork = `
                        <rect x="0" y="0" width="100" height="100" fill="#050508"/>
                        <g transform="translate(45, 50)">
                            <path d="M-36 0 A36 36 0 0 1 36 0 H14 A14 14 0 0 0 -14 0 Z" fill="#1e1b4b"/>
                            <path d="M-32 0 A32 32 0 0 1 32 0" fill="none" stroke="#4338ca" stroke-width="3.2" stroke-dasharray="10 3 4 2"/>
                            <path d="M-26 0 A26 26 0 0 1 26 0" fill="none" stroke="#be123c" stroke-width="2.6" stroke-dasharray="6 4 12 3"/>
                            <path d="M-20 0 A20 20 0 0 1 20 0" fill="none" stroke="#3730a3" stroke-width="3" stroke-dasharray="14 3 5 2"/>
                            <path d="M-15 0 A15 15 0 0 1 15 0" fill="none" stroke="#e11d48" stroke-width="2" stroke-dasharray="5 3 8 2"/>
                        </g>
                        <g transform="translate(55, 50)">
                            <path d="M-36 0 A36 36 0 0 0 36 0 H14 A14 14 0 0 1 -14 0 Z" fill="#1e1b4b"/>
                            <path d="M-32 0 A32 32 0 0 0 32 0" fill="none" stroke="#4338ca" stroke-width="3.2" stroke-dasharray="8 3 12 2"/>
                            <path d="M-26 0 A26 26 0 0 0 26 0" fill="none" stroke="#be123c" stroke-width="2.6" stroke-dasharray="11 3 5 3"/>
                            <path d="M-20 0 A20 20 0 0 0 20 0" fill="none" stroke="#3730a3" stroke-width="3" stroke-dasharray="6 2 14 3"/>
                            <path d="M-15 0 A15 15 0 0 0 15 0" fill="none" stroke="#e11d48" stroke-width="2" stroke-dasharray="7 3 4 2"/>
                        </g>
                    `;
                    break;
                case 'abaraya_mask':
                    artwork = `
                        <rect x="0" y="0" width="100" height="100" fill="#4c3568"/>
                        <path d="M36 96 C34 72 34 46 38 34 C42 26 56 26 60 36 C64 50 64 74 62 96 Z" fill="#8fa33b" stroke="#1c1917" stroke-width="1.8"/>
                        <path d="M36 46 Q26 58 22 68" fill="none" stroke="#8fa33b" stroke-width="4" stroke-linecap="round"/>
                        <path d="M36 46 Q26 58 22 68" fill="none" stroke="#1c1917" stroke-width="1.4" stroke-linecap="round"/>
                        <path d="M61 46 Q67 60 66 74" fill="none" stroke="#8fa33b" stroke-width="4" stroke-linecap="round"/>
                        <path d="M61 46 Q67 60 66 74" fill="none" stroke="#1c1917" stroke-width="1.4" stroke-linecap="round"/>
                        <polygon points="36,16 62,19 66,38 50,34 32,39" fill="#f8fafc" stroke="#1c1917" stroke-width="1.8" stroke-linejoin="round"/>
                        <circle cx="44" cy="24" r="2" fill="none" stroke="#1c1917" stroke-width="1.4"/>
                        <circle cx="55" cy="25" r="2" fill="none" stroke="#1c1917" stroke-width="1.4"/>
                        <path d="M45 29 Q49 33 54 29" fill="none" stroke="#1c1917" stroke-width="1.6" stroke-linecap="round"/>
                    `;
                    break;
                case 'fujiwara_hagane':
                    artwork = `
                        <rect x="0" y="0" width="100" height="100" fill="#cbd8d8"/>
                        <path d="M22 24 C18 36 22 48 28 44 C26 34 26 28 22 24 Z" fill="#f5d0d6" stroke="#c09ca4" stroke-width="1"/>
                        <path d="M26 58 C18 66 24 78 36 74 C30 68 30 62 26 58 Z" fill="#f5d0d6" stroke="#c09ca4" stroke-width="1"/>
                        <path d="M48 12 C56 14 60 22 52 24 C48 20 46 16 48 12 Z" fill="#f5d0d6" stroke="#c09ca4" stroke-width="1"/>
                        <path d="M40 94 L44 68 L62 66 L76 84 L68 94 Z" fill="#dce7e2" stroke="#3b82f6" stroke-width="1.5"/>
                        <path d="M44 54 L44 70 L56 68 L54 54 Z" fill="#fff5f5" stroke="#3b82f6" stroke-width="1.5"/>
                        <path d="M34 44 L31 50 L36 52 L36 60 C42 62 52 60 56 52 L56 36 L36 36 Z" fill="#fff5f5" stroke="#3b82f6" stroke-width="1.5" stroke-linejoin="round"/>
                        <path d="M28 42 C28 24 44 18 58 22 C70 26 74 40 68 54 L60 48 L56 54 L50 44 L42 46 L34 42 Z" fill="#fce4dc" stroke="#3b82f6" stroke-width="1.6" stroke-linejoin="round"/>
                        <ellipse cx="40" cy="45" rx="3" ry="2" fill="#2563eb"/>
                    `;
                    break;
                case 'otonashi_afu':
                    artwork = `
                        <rect x="0" y="0" width="100" height="100" fill="#f9a8c9"/>
                        <polygon points="34,12 52,10 46,24 30,22" fill="#27272a"/>
                        <path d="M20 74 C18 42 28 20 50 20 C72 20 82 42 80 74 L68 68 L32 68 Z" fill="#27272a"/>
                        <path d="M30 52 C30 34 70 34 70 52 C70 68 60 74 50 74 C40 74 30 68 30 52 Z" fill="#ffe4e6"/>
                        <path d="M26 48 L36 32 L44 46 L52 32 L60 46 L72 36 L74 52 L64 46 L34 46 Z" fill="#27272a"/>
                        <rect x="36" y="48" width="10" height="11" rx="4" fill="#db2777"/>
                        <circle cx="41" cy="54" r="3" fill="#fbcfe8"/>
                        <rect x="54" y="48" width="10" height="11" rx="4" fill="#db2777"/>
                        <circle cx="59" cy="54" r="3" fill="#fbcfe8"/>
                        <path d="M46 62 Q50 70 54 62 Z" fill="#fb7185"/>
                        <path d="M24 96 L30 72 L66 72 L72 96 Z" fill="#f43f5e"/>
                        <polygon points="40,74 56,74 48,84" fill="#18181b"/>
                        <ellipse cx="70" cy="76" rx="14" ry="18" fill="#ffffff" stroke="#cbd5e1" stroke-width="1.5"/>
                        <circle cx="65" cy="70" r="2" fill="#18181b"/>
                        <circle cx="76" cy="70" r="2" fill="#18181b"/>
                        <polygon points="69,73 73,73 71,76" fill="#f59e0b"/>
                    `;
                    break;
                case 'shimon_dark':
                    artwork = `
                        <rect x="0" y="0" width="100" height="100" fill="#18181b"/>
                        <circle cx="50" cy="48" r="40" fill="#d97706"/>
                        <path d="M20 96 L28 66 L72 66 L80 96 Z" fill="#09090b"/>
                        <path d="M34 52 C34 34 66 34 66 52 C66 66 58 72 50 72 C42 72 34 66 34 52 Z" fill="#e4e4e7"/>
                        <path d="M22 56 C20 30 34 18 50 18 C66 18 80 30 78 56 L68 48 L60 54 L50 38 L42 54 L32 48 Z" fill="#09090b"/>
                        <path d="M50 18 Q54 10 62 12" fill="none" stroke="#09090b" stroke-width="3" stroke-linecap="round"/>
                        <ellipse cx="42" cy="49" rx="4.5" ry="3" fill="#09090b"/>
                        <ellipse cx="58" cy="49" rx="4.5" ry="3" fill="#09090b"/>
                        <path d="M41 60 Q50 69 59 60 Q50 63 41 60 Z" fill="#09090b"/>
                        <path d="M24 78 L36 62 L44 64 L36 82 Z" fill="#d4d4d8" stroke="#09090b" stroke-width="1.5"/>
                        <path d="M76 78 L64 62 L56 64 L64 82 Z" fill="#d4d4d8" stroke="#09090b" stroke-width="1.5"/>
                    `;
                    break;
                case 'yotsugi':
                    artwork = `
                        <circle cx="50" cy="50" r="44" fill="#14b8a6"/>
                        <path d="M12 36 L88 20 L88 95 L12 95 Z" fill="#0f766e" opacity="0.45"/>
                        <path d="M24 96 L28 74 Q50 68 72 74 L76 96 Z" fill="#f8fafc"/>
                        <path d="M35 72 L38 62 L62 62 L65 72 Z" fill="#e2e8f0"/>
                        <path d="M33 46 C33 30 67 30 67 46 C67 60 58 67 50 67 C42 67 33 60 33 46 Z" fill="#ffe4e6"/>
                        <path d="M28 56 C26 30 38 22 50 22 C64 22 74 32 72 58 L66 50 L62 42 L54 46 L48 40 L40 47 L34 42 Z" fill="#ffffff"/>
                        <ellipse cx="44" cy="49" rx="3" ry="3.5" fill="#0d9488"/>
                        <circle cx="43.5" cy="48" r="1" fill="#ffffff"/>
                        <ellipse cx="58" cy="49" rx="3" ry="3.5" fill="#0d9488"/>
                        <circle cx="57.5" cy="48" r="1" fill="#ffffff"/>
                    `;
                    break;
                case 'nakiso':
                    artwork = `
                        <rect x="0" y="0" width="100" height="100" fill="#09090b"/>
                        <path d="M0 0 L24 0 L34 100 L0 100 Z" fill="#fda4af" opacity="0.7"/>
                        <path d="M26 96 C30 78 70 78 74 96 Z" fill="#18181b" stroke="#f8fafc" stroke-width="1.5"/>
                        <ellipse cx="48" cy="54" rx="17" ry="16" fill="#fff1f2"/>
                        <path d="M24 66 C22 36 34 24 50 24 C66 24 78 36 74 68 C68 62 66 52 62 46 L52 50 L42 46 C36 52 32 62 24 66 Z" fill="#f8fafc"/>
                        <ellipse cx="41" cy="54" rx="3.5" ry="2" fill="#94a3b8"/>
                        <ellipse cx="54" cy="54" rx="3.5" ry="2" fill="#94a3b8"/>
                        <g transform="translate(61, 29)">
                            <polygon points="0,-12 4,-3 13,-4 5,2 9,11 0,5 -9,11 -5,2 -13,-4 -4,-3" fill="#18181b" stroke="#cbd5e1" stroke-width="1"/>
                            <circle cx="0" cy="0" r="2" fill="#e2e8f0"/>
                        </g>
                    `;
                    break;
                case 'kairiki':
                    artwork = `
                        <rect x="0" y="0" width="100" height="100" fill="#ffffff"/>
                        <polygon points="0,35 100,15 100,32 0,52" fill="#c4b5fd" opacity="0.6"/>
                        <polygon points="0,65 100,45 100,62 0,82" fill="#c4b5fd" opacity="0.6"/>
                        <circle cx="34" cy="24" r="9" fill="#ffffff" stroke="#1e1b4b" stroke-width="2.5"/>
                        <circle cx="64" cy="24" r="9" fill="#ffffff" stroke="#1e1b4b" stroke-width="2.5"/>
                        <path d="M24 64 C22 32 34 20 50 20 C66 20 78 32 76 64 L68 78 L32 78 Z" fill="#ffffff" stroke="#1e1b4b" stroke-width="2.5"/>
                        <path d="M32 54 C32 36 68 36 68 54 C68 68 58 74 50 74 C42 74 32 68 32 54 Z" fill="#ffffff" stroke="#1e1b4b" stroke-width="2.5"/>
                        <path d="M32 48 L44 36 L52 54 L60 38 L68 48" fill="none" stroke="#1e1b4b" stroke-width="2.5" stroke-linejoin="round"/>
                        <circle cx="57" cy="54" r="4.5" fill="#6366f1"/>
                        <circle cx="56" cy="53" r="1.5" fill="#ffffff"/>
                    `;
                    break;
                case 'mikitop':
                    artwork = `
                        <rect x="0" y="0" width="100" height="62" fill="#e7e5e4"/>
                        <rect x="0" y="62" width="100" height="38" fill="#5eead4"/>
                        <path d="M32 82 C28 64 34 40 42 36 L58 36 C66 40 72 64 68 82 Z" fill="#ffffff" stroke="#1c1917" stroke-width="3"/>
                        <ellipse cx="50" cy="36" rx="13" ry="5" fill="#fef08a" stroke="#1c1917" stroke-width="2"/>
                        <ellipse cx="50" cy="35" rx="6" ry="3" fill="#eab308"/>
                        <path d="M48 41 Q50 50 53 41" fill="#ffffff" stroke="#1c1917" stroke-width="1.5"/>
                        <circle cx="43" cy="58" r="3" fill="none" stroke="#1c1917" stroke-width="2"/>
                        <circle cx="57" cy="58" r="3" fill="none" stroke="#1c1917" stroke-width="2"/>
                        <polyline points="49,65 52,67 49,69" fill="none" stroke="#1c1917" stroke-width="2"/>
                    `;
                    break;
                case 'maretu_knife':
                    artwork = `
                        <rect x="0" y="0" width="100" height="100" fill="#ffffff"/>
                        <circle cx="50" cy="50" r="44" fill="#09090b"/>
                        <ellipse cx="40" cy="70" rx="11" ry="7" transform="rotate(-22 40 70)" fill="#dc2626"/>
                        <rect x="47" y="20" width="4.5" height="50" fill="#dc2626"/>
                        <path d="M51.5 20 L66 34 L63 48 L67 60 L61 78 L58 55 L58 35 Z" fill="#dc2626"/>
                    `;
                    break;
                case 'aimaina_paint':
                    artwork = `
                        <rect x="0" y="0" width="100" height="100" fill="#f43f8e"/>
                        <path d="M28 46 Q18 76 42 82 Q32 72 34 52 Z" fill="#99f6e4" stroke="#09090b" stroke-width="2.5"/>
                        <path d="M72 46 Q82 76 58 82 Q68 72 66 52 Z" fill="#99f6e4" stroke="#09090b" stroke-width="2.5"/>
                        <path d="M28 48 C28 32 34 22 36 28 C42 25 58 25 64 28 C66 22 72 32 72 48 C72 64 62 72 50 72 C38 72 28 64 28 48 Z" fill="#ffffff" stroke="#09090b" stroke-width="2.5"/>
                        <path d="M54 26 L62 27 L62 42 Q59 45 57 40 L54 34 Z" fill="#ccfbf1"/>
                        <circle cx="40" cy="48" r="7.5" fill="#ffffff" stroke="#09090b" stroke-width="2.5"/>
                        <circle cx="40" cy="48" r="3.5" fill="#09090b"/>
                        <circle cx="60" cy="48" r="7.5" fill="#ffffff" stroke="#09090b" stroke-width="2.5"/>
                        <circle cx="60" cy="48" r="3.5" fill="#09090b"/>
                        <ellipse cx="50" cy="61" rx="5" ry="6" fill="#be123c" stroke="#09090b" stroke-width="2"/>
                    `;
                    break;
                case 'lonepi':
                    artwork = `
                        <rect x="0" y="0" width="100" height="100" fill="#f8fafc"/>
                        <rect x="0" y="62" width="100" height="38" fill="#581c87" opacity="0.8"/>
                        <path d="M10 38 Q50 8 90 38 Z" fill="#ffffff" stroke="#0f172a" stroke-width="2.5"/>
                        <line x1="50" y1="38" x2="50" y2="82" stroke="#0f172a" stroke-width="2.5"/>
                        <path d="M50 82 Q50 88 56 88 Q61 88 61 82" fill="none" stroke="#0f172a" stroke-width="3" stroke-linecap="round"/>
                        <circle cx="50" cy="52" r="18" fill="#ffffff" stroke="#0f172a" stroke-width="2.5"/>
                        <path d="M32 86 C32 68 68 68 68 86 Z" fill="#ffffff" stroke="#0f172a" stroke-width="2.5"/>
                        <circle cx="43" cy="52" r="2.5" fill="#0f172a"/>
                        <circle cx="57" cy="52" r="2.5" fill="#0f172a"/>
                        <path d="M47 59 Q50 64 53 59 Z" fill="#0f172a"/>
                    `;
                    break;
                case 'yukopi':
                    artwork = `
                        <rect x="0" y="0" width="100" height="100" fill="#ffffff"/>
                        <circle cx="50" cy="50" r="44" fill="none" stroke="#1e293b" stroke-width="1.5"/>
                        <path d="M40 28 C40 20 44 14 48 14 C51 14 52 18 52 22 L62 24 L58 29 L40 29 Z" fill="#ffffff" stroke="#1e293b" stroke-width="1.5"/>
                        <polygon points="40,17 34,19 40,20" fill="#facc15"/>
                        <rect x="44" y="21" width="7" height="2.5" fill="#38bdf8"/>
                        <path d="M26 60 L34 32 L66 32 L74 60 L64 56 L62 66 L38 66 L36 56 Z" fill="#fef08a" stroke="#1e293b" stroke-width="1.5"/>
                        <circle cx="50" cy="52" r="15" fill="#ffedd5" stroke="#1e293b" stroke-width="1.5"/>
                        <path d="M34 86 L40 68 L60 68 L66 86 Z" fill="#38bdf8" stroke="#1e293b" stroke-width="1.5"/>
                        <polygon points="44,68 56,68 50,78" fill="#ffffff"/>
                        <ellipse cx="44" cy="51" rx="3" ry="4" fill="#1e293b"/>
                        <ellipse cx="56" cy="51" rx="3" ry="4" fill="#1e293b"/>
                        <ellipse cx="50" cy="60" rx="3.5" ry="4.5" fill="#fda4af" stroke="#1e293b" stroke-width="1.2"/>
                    `;
                    break;
                case 'wotaku':
                    artwork = `
                        <rect x="0" y="0" width="100" height="100" fill="#09090b"/>
                        <ellipse cx="50" cy="14" rx="18" ry="4.5" fill="none" stroke="#ffffff" stroke-width="3"/>
                        <path d="M28 88 C26 42 36 24 50 24 C64 24 74 42 72 88 Z" fill="#d6b49c"/>
                        <path d="M34 34 Q50 20 66 34" fill="none" stroke="#fef3c7" stroke-width="5" stroke-linecap="round"/>
                        <circle cx="50" cy="48" r="14" fill="#fde6d8"/>
                        <path d="M26 94 C30 68 70 68 74 94 Z" fill="#18181b"/>
                        <polygon points="42,68 58,68 50,82" fill="#ffffff"/>
                        <circle cx="45" cy="48" r="2.2" fill="#27272a"/>
                        <circle cx="55" cy="48" r="2.2" fill="#27272a"/>
                    `;
                    break;
                case 'gyari':
                    artwork = `
                        <rect x="0" y="0" width="100" height="100" fill="#ffffff"/>
                        <path d="M28 96 L36 30 C38 18 62 18 64 30 L72 96 Z" fill="#60a5fa" stroke="#09090b" stroke-width="2.5"/>
                        <circle cx="37" cy="30" r="5" fill="#ffffff" stroke="#09090b" stroke-width="2"/>
                        <circle cx="37" cy="30" r="2" fill="#09090b"/>
                        <circle cx="63" cy="30" r="5" fill="#ffffff" stroke="#09090b" stroke-width="2"/>
                        <circle cx="63" cy="30" r="2" fill="#09090b"/>
                        <path d="M40 42 Q50 34 60 42 L56 64 Q50 68 44 64 Z" fill="#fef08a" stroke="#09090b" stroke-width="2"/>
                        <rect x="43" y="43" width="14" height="18" rx="3" fill="#ffffff" stroke="#09090b" stroke-width="1.8"/>
                        <line x1="43" y1="52" x2="57" y2="52" stroke="#09090b" stroke-width="1.5"/>
                        <line x1="47.5" y1="43" x2="47.5" y2="61" stroke="#09090b" stroke-width="1.2"/>
                        <line x1="52.5" y1="43" x2="52.5" y2="61" stroke="#09090b" stroke-width="1.2"/>
                    `;
                    break;
                case 'ayase_portrait':
                case 'ayase':
                    artwork = `
                        <rect x="0" y="0" width="100" height="100" fill="#e2e8f0"/>
                        <rect x="0" y="64" width="100" height="36" fill="#cbd5e1"/>
                        <line x1="0" y1="70" x2="100" y2="70" stroke="#64748b" stroke-width="2"/>
                        <path d="M54 28 C64 26 76 34 80 56 L58 64 Z" fill="#34d399"/>
                        <path d="M24 94 L28 58 L54 44 L76 48 L88 74 L74 80 L64 62 L54 78 L36 94 Z" fill="#1e293b"/>
                        <path d="M40 44 L54 44 L50 62 L38 60 Z" fill="#09090b"/>
                        <path d="M42 26 C42 16 58 16 58 28 L60 44 L54 44 L52 34 L46 34 L44 44 L38 44 Z" fill="#09090b"/>
                        <ellipse cx="49" cy="31" rx="5.5" ry="6.5" fill="#f1c2a5"/>
                        <path d="M36 44 L24 46 L28 56 L42 52 Z" fill="#f1c2a5"/>
                    `;
                    break;
                case 'nbuna_train':
                case 'nbuna':
                    artwork = `
                        <rect x="0" y="0" width="100" height="100" fill="#f5f5f0"/>
                        <rect x="10" y="16" width="22" height="36" rx="4" fill="#172554" stroke="#64748b" stroke-width="1.5"/>
                        <rect x="39" y="16" width="22" height="36" rx="4" fill="#172554" stroke="#64748b" stroke-width="1.5"/>
                        <rect x="68" y="16" width="22" height="36" rx="4" fill="#172554" stroke="#64748b" stroke-width="1.5"/>
                        <line x1="8" y1="34" x2="92" y2="34" stroke="#cbd5e1" stroke-width="1.8"/>
                        <line x1="8" y1="41" x2="92" y2="41" stroke="#cbd5e1" stroke-width="1.8"/>
                        <path d="M50 28 L44 20 M50 28 L56 21 M50 28 L57 29 M50 28 L43 30 M50 28 L50 18" stroke="#fde047" stroke-width="1.2" stroke-linecap="round"/>
                        <ellipse cx="44" cy="39" rx="9" ry="3" fill="#eab308"/>
                        <path d="M39 39 C39 34 49 34 49 39 Z" fill="#fde047"/>
                        <path d="M39 46 L48 46 L50 58 L38 58 Z" fill="#ffffff" stroke="#94a3b8" stroke-width="0.8"/>
                        <path d="M38 58 L52 58 L55 68 L42 68 Z" fill="#f87171"/>
                        <path d="M44 68 L44 82 L49 84" fill="none" stroke="#fed7aa" stroke-width="2.5" stroke-linecap="round"/>
                    `;
                    break;
                case 'syudou':
                    artwork = `
                        <rect x="0" y="0" width="100" height="100" fill="#050814"/>
                        <path d="M56 20 C47 20 43 26 45 34 L38 56 C35 65 43 72 55 70 L55 92 L59 92 L59 69 C70 67 76 57 69 47 C63 40 54 42 50 36 C48 31 51 27 57 27 Z" fill="#0ea5e9" stroke="#38bdf8" stroke-width="1.2"/>
                        <circle cx="48" cy="30" r="2" fill="#050814"/>
                        <path d="M58 24 L65 26 L58 29 Z" fill="#0ea5e9"/>
                    `;
                    break;
                case 'three':
                    artwork = `
                        <rect x="0" y="0" width="100" height="100" fill="#ffffff"/>
                        <path d="M24 28 L78 24" stroke="#18181b" stroke-width="5" stroke-linecap="round"/>
                        <path d="M56 16 C56 36 55 58 53 76" stroke="#18181b" stroke-width="5" stroke-linecap="round"/>
                        <path d="M54 38 C36 35 26 46 28 58 C30 68 44 68 53 56 C57 48 53 38 42 38" fill="none" stroke="#18181b" stroke-width="5" stroke-linecap="round" stroke-linejoin="round"/>
                        <circle cx="38" cy="49" r="2.2" fill="#18181b"/>
                        <circle cx="46" cy="49" r="2.2" fill="#18181b"/>
                        <path d="M40 53 C38 56 44 56 43 59 C42 61 38 61 39 63" fill="none" stroke="#18181b" stroke-width="2.2" stroke-linecap="round"/>
                    `;
                    break;
                case 'kikuo':
                    artwork = `
                        <!-- 淡い水色の背景 -->
                        <rect x="0" y="0" width="100" height="100" fill="#b8d8e3"/>
                        <!-- カラフルな短冊リボン風の髪（背面・左右） -->
                        <path d="M46 12 C24 14 8 36 4 68 L14 72 C18 44 30 24 48 20 Z" fill="#2563eb"/>
                        <path d="M48 12 C28 18 14 42 10 78 L20 80 C24 48 34 26 50 20 Z" fill="#fef08a"/>
                        <path d="M50 12 C34 22 20 48 16 84 L26 84 C30 52 38 30 52 20 Z" fill="#ef4444"/>
                        <path d="M52 12 C68 18 84 42 90 78 L80 80 C76 48 64 26 50 20 Z" fill="#2563eb"/>
                        <path d="M50 12 C64 22 78 48 84 84 L74 84 C70 52 60 30 48 20 Z" fill="#fef08a"/>
                        <path d="M54 12 C74 26 86 52 92 86 L84 88 C78 58 66 34 52 22 Z" fill="#ef4444"/>
                        <path d="M42 14 C28 24 22 44 20 68 L28 68 C30 46 36 28 46 20 Z" fill="#94a3b8"/>
                        <path d="M58 14 C70 24 76 44 78 68 L70 68 C68 46 62 28 54 20 Z" fill="#86efac"/>
                        <!-- 赤い2本のツノ -->
                        <path d="M32 32 C22 28 12 22 6 16 C14 16 24 18 34 24 Z" fill="#dc2626"/>
                        <path d="M68 32 C78 28 88 22 94 16 C86 16 76 18 66 24 Z" fill="#dc2626"/>
                        <path d="M80 22 C85 20 90 18 93 16 C89 16 84 17 79 19 Z" fill="#fef9c3"/>
                        <!-- 紺色のコートと白縁取り -->
                        <path d="M22 98 L30 62 L66 62 L74 98 Z" fill="#2e1065" stroke="#f8fafc" stroke-width="1.6"/>
                        <path d="M34 62 L48 70 L62 62" fill="none" stroke="#fde047" stroke-width="1.8"/>
                        <!-- トグルボタン -->
                        <circle cx="43" cy="75" r="2.2" fill="none" stroke="#f8fafc" stroke-width="1.3"/>
                        <circle cx="53" cy="75" r="2.2" fill="none" stroke="#f8fafc" stroke-width="1.3"/>
                        <line x1="43" y1="75" x2="53" y2="75" stroke="#facc15" stroke-width="2" stroke-linecap="round"/>
                        <circle cx="43" cy="83" r="2.2" fill="none" stroke="#f8fafc" stroke-width="1.3"/>
                        <circle cx="53" cy="83" r="2.2" fill="none" stroke="#f8fafc" stroke-width="1.3"/>
                        <line x1="43" y1="83" x2="53" y2="83" stroke="#facc15" stroke-width="2" stroke-linecap="round"/>
                        <circle cx="43" cy="91" r="2.2" fill="none" stroke="#f8fafc" stroke-width="1.3"/>
                        <circle cx="53" cy="91" r="2.2" fill="none" stroke="#f8fafc" stroke-width="1.3"/>
                        <line x1="43" y1="91" x2="53" y2="91" stroke="#facc15" stroke-width="2" stroke-linecap="round"/>
                        <!-- 両腕と手 -->
                        <path d="M32 66 L22 54 L32 48 L40 62 Z" fill="#2e1065" stroke="#f8fafc" stroke-width="1.4"/>
                        <circle cx="26" cy="50" r="6" fill="#f8fafc" stroke="#1e293b" stroke-width="1.2"/>
                        <path d="M64 62 L82 52 L86 62 L66 72 Z" fill="#2e1065" stroke="#f8fafc" stroke-width="1.4"/>
                        <circle cx="87" cy="56" r="5" fill="#f8fafc"/>
                        <!-- 輪郭と顔 -->
                        <path d="M30 46 C30 30 70 30 70 46 C70 60 60 66 50 66 C40 66 30 60 30 46 Z" fill="#f8fafc"/>
                        <!-- 前髪（カラフルな短冊＋黒髪） -->
                        <path d="M30 42 L34 24 L42 38 L48 20 L54 38 L62 24 L68 42 L60 36 L50 40 L40 36 Z" fill="#1e293b"/>
                        <polygon points="34,20 40,20 38,38 32,38" fill="#2563eb"/>
                        <polygon points="44,18 50,18 48,36 42,36" fill="#fef08a"/>
                        <polygon points="54,18 60,18 62,38 56,38" fill="#3b82f6"/>
                        <!-- 大きな瞳とチーク -->
                        <ellipse cx="40" cy="49" rx="4.5" ry="3.5" fill="#1e293b"/>
                        <circle cx="40" cy="49" r="2" fill="#0d9488"/>
                        <circle cx="39" cy="48" r="1" fill="#ffffff"/>
                        <ellipse cx="62" cy="48" rx="4.5" ry="3.5" fill="#1e293b"/>
                        <circle cx="62" cy="48" r="2" fill="#0d9488"/>
                        <circle cx="61" cy="47" r="1" fill="#ffffff"/>
                        <ellipse cx="37" cy="55" rx="3.5" ry="2.2" fill="#fda4af" opacity="0.75"/>
                        <ellipse cx="64" cy="54" rx="3.5" ry="2.2" fill="#fda4af" opacity="0.75"/>
                        <ellipse cx="51" cy="58" rx="1.8" ry="1.2" fill="#64748b"/>
                    `;
                    break;
                case 'tanita_collage':
                case 'tanita':
                    artwork = `
                        <rect x="0" y="0" width="100" height="100" fill="#e2e8f0"/>
                        <polygon points="10,12 52,6 44,44 8,36" fill="#334155"/>
                        <polygon points="56,14 92,24 82,62 46,48" fill="#cbd5e1" stroke="#475569" stroke-width="1"/>
                        <polygon points="16,46 58,34 68,78 24,86" fill="#1e293b"/>
                        <polygon points="44,54 88,48 84,88 38,92" fill="#f8fafc" stroke="#64748b" stroke-width="1"/>
                        <text x="26" y="42" fill="#be185d" font-size="11" font-weight="bold" font-family="serif" transform="rotate(-12 26 42)">彼は天井から</text>
                        <text x="32" y="66" fill="#be185d" font-size="11" font-weight="bold" font-family="serif" transform="rotate(8 32 66)">見ている</text>
                        <path d="M12 24 C28 10 46 38 30 62 C18 80 48 92 78 78" fill="none" stroke="#ffffff" stroke-width="4" stroke-linecap="round"/>
                        <path d="M64 16 C82 28 74 58 88 74" fill="none" stroke="#ffffff" stroke-width="3" stroke-linecap="round"/>
                    `;
                    break;
                case 'marasy':
                    artwork = `
                        <rect x="20" y="34" width="60" height="36" rx="4" fill="#ffffff"/>
                        <line x1="32" y1="34" x2="32" y2="70" stroke="#0f172a" stroke-width="2"/>
                        <line x1="44" y1="34" x2="44" y2="70" stroke="#0f172a" stroke-width="2"/>
                        <line x1="56" y1="34" x2="56" y2="70" stroke="#0f172a" stroke-width="2"/>
                        <line x1="68" y1="34" x2="68" y2="70" stroke="#0f172a" stroke-width="2"/>
                        <rect x="28" y="34" width="8" height="20" fill="#0f172a"/>
                        <rect x="40" y="34" width="8" height="20" fill="#0f172a"/>
                        <rect x="64" y="34" width="8" height="20" fill="#0f172a"/>
                    `;
                    break;
                case 'yukisan_watercolor':
                case 'yukisan':
                    artwork = `
                        <rect x="0" y="0" width="100" height="100" fill="#cbd5e1"/>
                        <circle cx="34" cy="46" r="24" fill="#ea580c" opacity="0.85"/>
                        <circle cx="48" cy="64" r="20" fill="#15803d" opacity="0.65"/>
                        <circle cx="38" cy="30" r="14" fill="#facc15" opacity="0.7"/>
                        <circle cx="62" cy="66" r="14" fill="#f97316" opacity="0.75"/>
                        <path d="M44 26 C56 22 68 30 72 48 C74 64 68 82 54 88 L42 86 L48 64 L32 68 L30 62 L52 48 L44 36 Z" fill="#ffffff" stroke="#64748b" stroke-width="1.2"/>
                        <path d="M40 28 C38 20 48 18 54 24 L50 32 Z" fill="#f8fafc" stroke="#64748b" stroke-width="1"/>
                    `;
                    break;
                case 'siinamota':
                    artwork = `
                        <polygon points="50,46 24,32 28,58" fill="#ffffff"/>
                        <polygon points="50,46 76,32 72,58" fill="#ffffff"/>
                        <circle cx="50" cy="46" r="7" fill="${a}"/>
                        <path d="M46 52 L36 74 M54 52 L64 74" stroke="#ffffff" stroke-width="4" stroke-linecap="round"/>
                    `;
                    break;
                case 'hanyuu_girl':
                case 'hanyuu':
                    artwork = `
                        <rect x="0" y="0" width="100" height="100" fill="#1e293b"/>
                        <path d="M0 0 L100 0 L100 44 L0 58 Z" fill="#c2410c"/>
                        <circle cx="34" cy="20" r="8" fill="#fb923c" stroke="#1e293b" stroke-width="2"/>
                        <path d="M22 96 L28 60 L66 64 L74 96 Z" fill="#64748b"/>
                        <polygon points="40,62 56,64 48,84" fill="#f1f5f9"/>
                        <path d="M24 62 L24 34 L36 28 L42 42 L34 64 Z" fill="#64748b" stroke="#0f172a" stroke-width="1.5"/>
                        <path d="M26 48 C24 30 36 22 50 22 C64 22 76 32 74 52 L64 56 L36 56 Z" fill="#09090b"/>
                        <path d="M60 32 C72 34 78 44 74 56 L62 54 Z" fill="#38bdf8"/>
                        <ellipse cx="48" cy="48" rx="13" ry="12" fill="#e2b49a"/>
                        <path d="M34 44 L42 36 L47 45 L53 36 L60 44 L56 32 L38 32 Z" fill="#09090b"/>
                        <ellipse cx="42" cy="46" rx="2.5" ry="1.8" fill="#451a03"/>
                        <ellipse cx="54" cy="46" rx="2.5" ry="1.8" fill="#451a03"/>
                    `;
                    break;
                case 'tsumiki_face':
                case 'tsumiki':
                    artwork = `
                        <rect x="0" y="0" width="100" height="100" fill="#ffffff"/>
                        <line x1="20" y1="42" x2="43" y2="41" stroke="#09090b" stroke-width="3.5" stroke-linecap="round"/>
                        <line x1="57" y1="41" x2="80" y2="41" stroke="#09090b" stroke-width="3.5" stroke-linecap="round"/>
                        <path d="M26 42 C26 56 29 66 35 66 C40 66 42 56 41 42 Z" fill="#09090b"/>
                        <path d="M61 41 C61 56 64 66 70 66 C75 66 77 56 76 41 Z" fill="#09090b"/>
                        <circle cx="50" cy="76" r="1.8" fill="#09090b"/>
                    `;
                    break;
                case 'teniwoha':
                    artwork = `
                        <rect x="0" y="0" width="100" height="100" fill="#09090b"/>
                        <path d="M52 16 C44 26 30 38 30 56 C30 70 40 80 54 80 C68 80 76 70 76 58 C76 42 58 28 52 16 Z" fill="#ffffff"/>
                        <path d="M54 42 C44 42 38 50 38 60 C38 70 46 76 56 76 C65 76 70 69 70 61 C70 53 63 48 56 48 C50 48 46 53 46 59 C46 64 50 67 55 67 C59 67 62 64 62 60" fill="none" stroke="#09090b" stroke-width="4.5" stroke-linecap="round"/>
                    `;
                    break;
                case 'hiiragi':
                    artwork = `
                        <rect x="0" y="0" width="100" height="100" fill="#d9531e"/>
                        <path d="M62 88 L98 88 L98 98 L58 98 Z" fill="#e2e8f0" stroke="#1e293b" stroke-width="1.5"/>
                        <path d="M18 98 C24 72 44 58 64 62 L76 82 L44 98 Z" fill="#e2e8f0" stroke="#1e293b" stroke-width="2"/>
                        <path d="M36 58 L42 74 L58 66 Z" fill="#cbd5e1" stroke="#1e293b" stroke-width="1.8"/>
                        <path d="M28 84 L48 76 L62 66 L64 74 L46 86 Z" fill="#e2e8f0" stroke="#1e293b" stroke-width="1.8"/>
                        <path d="M58 64 L64 56 L68 62 L62 68 Z" fill="#e2e8f0" stroke="#1e293b" stroke-width="1.6"/>
                        <circle cx="66" cy="60" r="4" fill="#f5d0fe" stroke="#1e293b" stroke-width="1.4"/>
                        <circle cx="71" cy="57" r="4" fill="#f5d0fe" stroke="#1e293b" stroke-width="1.4"/>
                        <circle cx="70" cy="63" r="4" fill="#f5d0fe" stroke="#1e293b" stroke-width="1.4"/>
                        <circle cx="65" cy="65" r="4" fill="#f5d0fe" stroke="#1e293b" stroke-width="1.4"/>
                        <circle cx="67" cy="61" r="1.8" fill="#fde047"/>
                        <path d="M84 54 L88 58 L84 62 L81 58 Z" fill="#f5d0fe" stroke="#1e293b" stroke-width="1.2"/>
                        <path d="M94 58 L98 62 L94 66 L91 62 Z" fill="#f5d0fe" stroke="#1e293b" stroke-width="1.2"/>
                        <path d="M10 14 C24 2 52 2 74 18 L86 24 L68 26 L84 36 L62 34 L76 46 L52 40 L58 56 L36 56 L26 44 L14 34 L12 18 Z" fill="#e2e8f0" stroke="#1e293b" stroke-width="2"/>
                        <path d="M40 52 C48 48 68 46 98 46 L98 54 C74 54 54 56 40 58 Z" fill="#e2e8f0" stroke="#1e293b" stroke-width="2"/>
                        <path d="M46 52 L52 48 L56 53 L50 57 Z" fill="#cbd5e1" stroke="#1e293b" stroke-width="1.4"/>
                        <path d="M56 50 L62 47 L66 52 L60 56 Z" fill="#cbd5e1" stroke="#1e293b" stroke-width="1.4"/>
                        <path d="M66 49 L72 46 L76 51 L70 55 Z" fill="#cbd5e1" stroke="#1e293b" stroke-width="1.4"/>
                        <path d="M26 24 C24 38 28 50 40 56 L54 54 L62 40 L48 24 Z" fill="#e2e8f0" stroke="#1e293b" stroke-width="1.8"/>
                        <path d="M36 32 Q44 30 50 34" fill="none" stroke="#1e293b" stroke-width="2" stroke-linecap="round"/>
                        <circle cx="43" cy="36" r="2.2" fill="#1e293b"/>
                        <path d="M36 46 Q42 50 48 47" fill="none" stroke="#1e293b" stroke-width="1.8" stroke-linecap="round"/>
                    `;
                    break;
                case 'mimi_bunny_dress':
                case 'mimi':
                    artwork = `
                        <rect x="0" y="0" width="100" height="100" fill="#fef3e2"/>
                        <path d="M34 52 C24 68 18 82 28 90 C44 96 68 92 78 82 C72 68 62 56 52 50 Z" fill="#94a3b8" stroke="#475569" stroke-width="1.2"/>
                        <path d="M28 90 C40 94 60 92 74 84 C62 84 44 84 28 90 Z" fill="#fda4af"/>
                        <path d="M58 48 C68 42 74 52 66 60 Z" fill="#cbd5e1"/>
                        <circle cx="44" cy="36" r="8" fill="#fed7aa"/>
                        <path d="M40 30 C38 24 46 22 50 28 L44 36 Z" fill="#f472b6"/>
                        <path d="M44 26 C32 16 20 16 14 20 C22 24 32 26 42 28 Z" fill="#f472b6"/>
                        <path d="M48 26 C58 18 68 20 74 26 C66 28 56 28 48 28 Z" fill="#f472b6"/>
                    `;
                    break;
                case 'john_rose_fox':
                case 'john':
                    artwork = `
                        <rect x="0" y="0" width="100" height="100" fill="#9f4a54"/>
                        <text x="12" y="34" fill="none" stroke="#fce7f3" stroke-width="1" font-size="14" font-family="Georgia, serif" transform="rotate(-24 12 34)">ROSE</text>
                        <path d="M52 44 C52 32 68 32 70 46 L68 74 L48 74 Z" fill="#fce7f3" stroke="#4c1d24" stroke-width="1.2"/>
                        <path d="M46 56 L58 56 L62 76 L42 76 Z" fill="#ffffff" stroke="#4c1d24" stroke-width="1.2"/>
                        <polygon points="44,48 54,44 52,54" fill="#ffffff" stroke="#4c1d24" stroke-width="1.2"/>
                        <line x1="46" y1="60" x2="34" y2="56" stroke="#fce7f3" stroke-width="2"/>
                        <circle cx="33" cy="54" r="2.2" fill="#38bdf8"/>
                    `;
                    break;
                case 'kanaria_rose':
                case 'crown':
                    artwork = `
                        <rect x="0" y="0" width="100" height="100" fill="#b91c1c"/>
                        <circle cx="50" cy="48" r="26" fill="#fef08a"/>
                        <path d="M36 44 C36 34 64 34 64 44 C64 56 56 62 50 62 C44 62 36 56 36 44 Z" fill="#dc2626"/>
                        <circle cx="44" cy="46" r="2.5" fill="#fef08a"/>
                        <circle cx="56" cy="46" r="2.5" fill="#fef08a"/>
                        <polygon points="36,30 43,20 50,28 57,20 64,30" fill="#facc15"/>
                    `;
                    break;
                case 'ryo_handdrawn':
                case 'melt':
                    artwork = `
                        <rect x="0" y="0" width="100" height="100" fill="#ffffff"/>
                        <path d="M23 44 L23 73 M23 53 C25 46 31 44 36 46" fill="none" stroke="#09090b" stroke-width="3.2" stroke-linecap="round" stroke-linejoin="round"/>
                        <path d="M43 46 L50 61 M58 46 L45 81" fill="none" stroke="#09090b" stroke-width="3.2" stroke-linecap="round" stroke-linejoin="round"/>
                        <path d="M72 47 C64 47 61 54 62 62 C63 69 70 72 77 69 C83 66 84 57 80 51 C78 48 75 47 72 47 Z" fill="none" stroke="#09090b" stroke-width="3.2" stroke-linecap="round" stroke-linejoin="round"/>
                        <circle cx="67" cy="36" r="5" fill="#ffffff" stroke="#09090b" stroke-width="2.4"/>
                        <circle cx="66" cy="36" r="1.4" fill="#09090b"/>
                        <circle cx="79" cy="34" r="5" fill="#ffffff" stroke="#09090b" stroke-width="2.4"/>
                        <polyline points="81,32 77,34 81,36" fill="none" stroke="#09090b" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"/>
                    `;
                    break;
                case 'kyukurarin':
                    artwork = `
                        <rect x="0" y="0" width="100" height="100" fill="#f7cfd4"/>
                        <path d="M72 10 L86 10 L86 24 Q76 23 72 19 Z" fill="#ffffff" stroke="#e49aa4" stroke-width="2"/>
                        <path d="M18 76 L32 76 L32 90 L18 90 Z" fill="#ffffff" stroke="#e49aa4" stroke-width="2"/>
                        <path d="M72 19 C52 17 24 30 18 52 C13 70 16 78 18 76 C22 82 44 86 64 78 C82 70 90 50 86 24" fill="#ffffff" stroke="#e49aa4" stroke-width="2.2" stroke-linejoin="round"/>
                        <path d="M58 29 Q64 27 70 30" fill="none" stroke="#e49aa4" stroke-width="2.2" stroke-linecap="round"/>
                        <path d="M72 29 Q77 27 81 30" fill="none" stroke="#e49aa4" stroke-width="2.2" stroke-linecap="round"/>
                        <path d="M64 35 Q69 39 74 35" fill="none" stroke="#e49aa4" stroke-width="2.2" stroke-linecap="round"/>
                    `;
                    break;
                case 'lagtrain':
                    artwork = `
                        <rect x="0" y="0" width="100" height="100" fill="#a3a3a3"/>
                        <path d="M22 4 C20 34 22 60 24 84 L38 84 C36 60 40 34 42 4 Z" fill="#09090b"/>
                        <path d="M58 4 C60 34 64 60 62 84 L76 84 C78 60 80 34 78 4 Z" fill="#09090b"/>
                        <path d="M22 76 L39 76 L41 92 C34 96 20 94 20 88 Z" fill="#09090b"/>
                        <path d="M61 76 L78 76 L80 88 C80 94 66 96 59 92 Z" fill="#09090b"/>
                        <path d="M26 78 L35 81 M35 78 L26 81 M27 83 L34 86 M34 83 L27 86" stroke="#f8fafc" stroke-width="1.6" stroke-linecap="round"/>
                        <path d="M65 78 L74 81 M74 78 L65 81 M66 83 L73 86 M73 83 L66 86" stroke="#f8fafc" stroke-width="1.6" stroke-linecap="round"/>
                    `;
                    break;
                case 'guitar':
                    artwork = `
                        <rect x="0" y="0" width="100" height="100" fill="#09090b"/>
                        <path d="M12 42 Q50 62 88 42 Q50 52 12 42 Z" fill="#f8fafc" stroke="#f8fafc" stroke-width="3" stroke-linejoin="round"/>
                        <polygon points="18,47 22,72 28,51" fill="#f8fafc"/>
                        <polygon points="44,54 50,82 56,54" fill="#f8fafc"/>
                        <polygon points="72,51 78,72 82,47" fill="#f8fafc"/>
                        <path d="M66 53 C58 68 58 84 68 84 C78 84 78 68 70 53" fill="none" stroke="#f8fafc" stroke-width="4.5" stroke-linejoin="round"/>
                    `;
                    break;
                case 'equalizer':
                    artwork = `
                        <rect x="0" y="0" width="100" height="100" fill="#ffffff"/>
                        <polygon points="16,24 38,10 38,88 16,74" fill="#09090b"/>
                        <polygon points="22,34 32,28 32,70 22,64" fill="#ffffff"/>
                        <polygon points="27,48 38,44 38,66 27,64" fill="#09090b"/>
                        <polygon points="41,28 45,25 45,76 41,72" fill="#09090b"/>
                        <polygon points="48,38 56,34 56,70 48,66" fill="#09090b"/>
                        <polygon points="51,43 54,41 54,62 51,60" fill="#ffffff"/>
                        <polygon points="58,42 63,39 63,65 58,62" fill="#09090b"/>
                        <polygon points="73,26 76,42 88,32 80,48 94,50 80,56 88,70 76,60 73,76 69,60 58,68 66,54 54,50 66,46 58,34 69,42" fill="#09090b"/>
                        <circle cx="73" cy="51" r="9.5" fill="#ffffff"/>
                        <circle cx="67" cy="43" r="3.5" fill="#09090b"/>
                        <circle cx="79" cy="43" r="3.5" fill="#09090b"/>
                        <circle cx="73" cy="52" r="8" fill="#09090b"/>
                        <circle cx="70.5" cy="49.5" r="1.5" fill="#ffffff"/>
                        <circle cx="75.5" cy="49.5" r="1.5" fill="#ffffff"/>
                        <path d="M68 55 Q73 51 78 55" fill="none" stroke="#ffffff" stroke-width="1.5" stroke-linecap="round"/>
                    `;
                    break;
                case 'nayutan_alien':
                case 'ufo':
                    artwork = `
                        <rect x="0" y="0" width="100" height="100" fill="#18b6f6"/>
                        <path d="M22 72 C20 40 32 24 50 24 C68 24 80 40 78 72 L68 78 L32 78 Z" fill="#ffffff" stroke="#1e293b" stroke-width="2.2"/>
                        <path d="M32 54 L32 74 C32 82 68 82 68 74 L68 54 L56 54 L56 50 L44 50 L44 54 Z" fill="#ffffff" stroke="#1e293b" stroke-width="2.2"/>
                        <path d="M36 44 C28 38 24 30 26 24" fill="none" stroke="#1e293b" stroke-width="2" stroke-linecap="round"/>
                        <circle cx="26" cy="24" r="2.2" fill="none" stroke="#1e293b" stroke-width="1.8"/>
                        <path d="M64 44 C72 38 76 30 74 24" fill="none" stroke="#1e293b" stroke-width="2" stroke-linecap="round"/>
                        <circle cx="74" cy="24" r="2.2" fill="none" stroke="#1e293b" stroke-width="1.8"/>
                        <path d="M36 60 H46 A5 5 0 0 1 36 60 Z" fill="none" stroke="#1e293b" stroke-width="2"/>
                        <path d="M54 60 H64 A5 5 0 0 1 54 60 Z" fill="none" stroke="#1e293b" stroke-width="2"/>
                        <polyline points="48,70 50,72 52,70" fill="none" stroke="#1e293b" stroke-width="1.8"/>
                    `;
                    break;
                case 'synth':
                    artwork = `
                        <rect x="0" y="0" width="100" height="100" fill="#e5e1df"/>
                        <ellipse cx="36" cy="50" rx="18" ry="16" fill="none" stroke="#09090b" stroke-width="1.3"/>
                        <ellipse cx="42" cy="50" rx="18" ry="16" fill="none" stroke="#09090b" stroke-width="1.3"/>
                        <ellipse cx="48" cy="50" rx="18" ry="16" fill="none" stroke="#09090b" stroke-width="1.3"/>
                        <ellipse cx="36" cy="50" rx="10" ry="14" fill="#09090b"/>
                        <path d="M68 32 A18 18 0 1 0 74 66 L76 58 L82 62 A18 18 0 0 0 82 40 L75 44 L74 36 Z" fill="#09090b"/>
                    `;
                    break;
                case 'satsuki_window':
                case 'hypnosis':
                    artwork = `
                        <rect x="0" y="0" width="100" height="100" fill="#f1f5f9"/>
                        <path d="M22 94 C22 64 30 30 50 28 C70 30 78 64 78 94 Z" fill="#ffffff" stroke="#94a3b8" stroke-width="1.5"/>
                        <path d="M44 36 C56 32 68 42 70 68 L44 68 Z" fill="#09090b" stroke="#334155" stroke-width="2"/>
                        <rect x="44" y="46" width="26" height="13" rx="1.5" fill="#ffffff" stroke="#3b82f6" stroke-width="1.2"/>
                        <rect x="44" y="46" width="26" height="3.5" fill="#2563eb"/>
                        <rect x="53" y="54" width="8" height="3.5" fill="#e2e8f0" stroke="#64748b" stroke-width="0.6"/>
                        <path d="M66 64 L74 60 L78 72 L68 76 Z" fill="#e2d4d0"/>
                    `;
                    break;
                case 'crescent':
                    artwork = `
                        <rect x="0" y="0" width="100" height="100" fill="#e5ba24"/>
                        <path d="M62 66 L84 96 L98 84 L82 64 Q74 58 66 64 Z" fill="#09090b"/>
                        <line x1="56" y1="62" x2="68" y2="75" stroke="#09090b" stroke-width="6" stroke-linecap="round"/>
                        <circle cx="44" cy="48" r="26" fill="#ffffff" stroke="#1e293b" stroke-width="2.5"/>
                        <circle cx="44" cy="48" r="23.5" fill="none" stroke="#cbd5e1" stroke-width="1.2"/>
                        <text x="44" y="54" text-anchor="middle" fill="#09090b" font-size="14" font-weight="900" font-family="Arial Black, sans-serif">r-906</text>
                    `;
                    break;
                case 'hiiragi_magne_kanji':
                    artwork = `
                        <defs>
                            <radialGradient id="hiiragiGrad" cx="50%" cy="50%" r="55%">
                                <stop offset="0%" stop-color="#f8fafc"/>
                                <stop offset="100%" stop-color="#64748b"/>
                            </radialGradient>
                        </defs>
                        <rect x="0" y="0" width="100" height="100" fill="url(#hiiragiGrad)"/>
                        <text x="50" y="54" text-anchor="middle" fill="#1e293b" font-size="12" font-family="serif" letter-spacing="1.5">マグネタイト</text>
                        <text x="48" y="69" text-anchor="middle" fill="#09090b" font-size="48" font-weight="bold" font-family="serif">柊</text>
                    `;
                    break;
                case 'niru_cube_stairs':
                    artwork = `
                        <rect x="0" y="0" width="100" height="100" fill="#f8fafc"/>
                        <polygon points="24,42 52,32 78,42 50,54" fill="#fef08a" stroke="#475569" stroke-width="1.2"/>
                        <polygon points="24,42 50,54 50,82 24,70" fill="#fb923c" stroke="#475569" stroke-width="1.2"/>
                        <polygon points="50,54 78,42 78,70 50,82" fill="#86efac" stroke="#475569" stroke-width="1.2"/>
                        <polygon points="32,48 42,53 42,64 32,59" fill="#ea580c"/>
                        <polygon points="56,56 68,51 68,63 56,68" fill="#f43f5e"/>
                        <circle cx="38" cy="67" r="4.5" fill="#3b82f6"/>
                        <circle cx="44" cy="70" r="4.5" fill="#2563eb"/>
                        <polygon points="54,48 74,34 78,38 58,52" fill="#fde047" stroke="#78350f" stroke-width="1"/>
                        <path d="M24 42 Q16 26 28 18 Q36 22 32 34" fill="none" stroke="#eab308" stroke-width="3"/>
                    `;
                    break;
                case 'orangestar_girl':
                case 'sky':
                    artwork = `
                        <rect x="0" y="0" width="100" height="100" fill="#d9e088"/>
                        <path d="M46 72 L86 64 C94 64 98 76 96 96 L42 96 Z" fill="#facc15" stroke="#ca8a04" stroke-width="1.5"/>
                        <path d="M28 52 C26 24 42 16 62 22 C76 26 82 44 76 74 L60 76 L62 46 L48 34 L36 46 Z" fill="#fef08a" stroke="#eab308" stroke-width="1.5"/>
                        <path d="M34 48 C34 32 56 30 62 46 C64 60 56 72 46 72 C38 72 34 62 34 48 Z" fill="#fff7ed"/>
                        <ellipse cx="41" cy="45" rx="3.2" ry="4.5" fill="#fde047" stroke="#a16207" stroke-width="1.2"/>
                        <circle cx="40.5" cy="44" r="1.2" fill="#ffffff"/>
                        <path d="M22 86 L34 68 L42 74 L34 94 Z" fill="#fff7ed" stroke="#94a3b8" stroke-width="1.2"/>
                    `;
                    break;
                case 'balloon':
                    artwork = `
                        <rect x="0" y="0" width="100" height="100" fill="#f3f0d8"/>
                        <path d="M66 38 C54 32 44 20 38 10 M54 32 C50 24 44 20 40 16 M62 36 C64 26 68 18 76 14 M68 38 C76 34 84 32 90 34" fill="none" stroke="#4a4238" stroke-width="1.6" stroke-linecap="round"/>
                        <circle cx="42" cy="18" r="2.2" fill="#f472b6"/>
                        <circle cx="74" cy="18" r="2.4" fill="#fb7185"/>
                        <circle cx="84" cy="33" r="2" fill="#f472b6"/>
                        <polygon points="82,36 90,35 90,56 80,58" fill="#ffffff" stroke="#1e293b" stroke-width="1.8"/>
                        <polygon points="80,58 24,88 38,94 86,62" fill="#0f172a"/>
                        <polygon points="80,58 88,56 86,62 38,94 24,88" fill="#1e1b2e" stroke="#09090b" stroke-width="1.5"/>
                        <polygon points="24,88 38,94 56,88 42,84" fill="#ffffff" stroke="#1e293b" stroke-width="1.4"/>
                        <path d="M46 89 L46 82 M46 85 L43 82 M46 86 L49 83" stroke="#15803d" stroke-width="1.4" stroke-linecap="round"/>
                        <circle cx="43" cy="81" r="1.8" fill="#f43f5e"/>
                        <circle cx="49" cy="82" r="1.8" fill="#fb7185"/>
                        <text x="12" y="54" fill="#1e1b18" font-size="13" font-style="italic" font-weight="bold" font-family="Georgia, serif">Corridor</text>
                    `;
                    break;
                case 'pierrot':
                    artwork = `
                        <rect x="0" y="0" width="100" height="100" fill="#ffffff"/>
                        <path d="M26 98 L32 76 L68 76 L74 98 Z" fill="#f8fafc" stroke="#334155" stroke-width="1.6"/>
                        <polygon points="38,76 50,86 62,76" fill="#e2e8f0" stroke="#475569" stroke-width="1.2"/>
                        <line x1="50" y1="86" x2="50" y2="98" stroke="#475569" stroke-width="1.4"/>
                        <path d="M31 48 C31 32 69 32 69 48 C69 64 59 73 50 73 C41 73 31 64 31 48 Z" fill="#fff1eb" stroke="#334155" stroke-width="1.5"/>
                        <path d="M24 58 C22 28 36 18 50 18 C64 18 78 28 76 58 L70 50 L66 42 L56 46 L50 32 L44 46 L34 42 L30 50 Z" fill="#27272a"/>
                        <ellipse cx="41" cy="52" rx="4" ry="4.5" fill="#18181b"/>
                        <circle cx="40" cy="50.5" r="1.4" fill="#ffffff"/>
                        <ellipse cx="59" cy="52" rx="4" ry="4.5" fill="#18181b"/>
                        <circle cx="58" cy="50.5" r="1.4" fill="#ffffff"/>
                        <path d="M46 64 Q50 67 54 64" fill="none" stroke="#9f1239" stroke-width="1.4" stroke-linecap="round"/>
                    `;
                    break;
                case 'nulut_nekomimi':
                    artwork = `
                        <rect x="0" y="0" width="100" height="100" fill="#d4d4d8"/>
                        <path d="M22 96 C26 76 38 68 50 68 C62 68 74 76 78 96 Z" fill="#18181b"/>
                        <path d="M24 88 Q50 76 76 88 L74 96 L26 96 Z" fill="#ea580c"/>
                        <polygon points="40,70 50,82 60,70" fill="#f8fafc"/>
                        <polygon points="28,36 24,10 44,24" fill="#3f3f46"/>
                        <polygon points="29,31 27,16 39,25" fill="#fda4af"/>
                        <polygon points="72,36 76,10 56,24" fill="#3f3f46"/>
                        <polygon points="71,31 73,16 61,25" fill="#fda4af"/>
                        <path d="M26 52 C24 28 36 20 50 20 C64 20 76 28 74 54 L68 62 L32 62 Z" fill="#3f3f46"/>
                        <path d="M34 46 C34 32 66 32 66 46 C66 58 58 64 50 64 C42 64 34 58 34 46 Z" fill="#f5d0c5"/>
                        <path d="M26 42 L42 32 L48 52 L54 34 L72 44 L66 28 L34 28 Z" fill="#3f3f46"/>
                        <ellipse cx="42" cy="46" rx="4" ry="3" fill="#7c2d12"/>
                        <ellipse cx="58" cy="45" rx="4" ry="3" fill="#7c2d12"/>
                        <path d="M46 54 Q51 51 56 54 L54 58 Q49 58 46 54 Z" fill="#f8fafc" stroke="#18181b" stroke-width="1.2"/>
                    `;
                    break;
                case 'shinkai_octo_glass':
                case 'shinkai_octo':
                    artwork = `
                        <rect x="0" y="0" width="100" height="100" fill="#1e2a5a"/>
                        <path d="M36 44 C26 30 22 18 30 14 C36 12 40 24 44 40" fill="none" stroke="#d8b4fe" stroke-width="4.5" stroke-linecap="round"/>
                        <path d="M48 44 C44 26 48 12 56 12 C62 12 60 26 54 44" fill="none" stroke="#e9d5ff" stroke-width="5" stroke-linecap="round"/>
                        <path d="M58 46 C68 34 80 34 82 42 C84 48 70 52 58 50" fill="none" stroke="#c084fc" stroke-width="4.5" stroke-linecap="round"/>
                        <path d="M34 44 H66 L63 66 C61 76 39 76 37 66 Z" fill="rgba(255,255,255,0.2)" stroke="#e2e8f0" stroke-width="2"/>
                        <path d="M38 56 H62 L60 66 C59 73 41 73 40 66 Z" fill="#c084fc" opacity="0.6"/>
                        <line x1="50" y1="74" x2="50" y2="96" stroke="#e2e8f0" stroke-width="2.5"/>
                    `;
                    break;
                case 'tokyo_manaka_dog':
                case 'tokyo_manaka':
                    artwork = `
                        <rect x="0" y="0" width="100" height="100" fill="#52525b"/>
                        <path d="M16 96 C22 72 28 54 32 34 C34 24 42 24 44 34 L54 34 C56 26 64 26 64 36 L78 40 L76 52 L66 52 C68 68 66 84 62 96 Z" fill="#18181b"/>
                        <path d="M34 96 C34 74 38 60 44 54 L66 52 L66 64 C68 76 64 88 58 96 Z" fill="#d4d4d8"/>
                        <rect x="44" y="40" width="15" height="11" rx="2" fill="#09090b" stroke="#27272a" stroke-width="1.5"/>
                        <rect x="61" y="39" width="8" height="9" rx="1.5" fill="#09090b"/>
                        <line x1="36" y1="43" x2="44" y2="43" stroke="#09090b" stroke-width="2.5"/>
                        <polygon points="73,40 78,40 76,44" fill="#09090b"/>
                        <path d="M66 52 C66 58 72 58 72 52 Z" fill="#a1a1aa"/>
                    `;
                    break;
                case 'ino_utsuha':
                    artwork = `
                        <rect x="0" y="0" width="100" height="100" fill="#d9e2ec"/>
                        <rect x="0" y="0" width="38" height="36" fill="#4d7c0f" opacity="0.65"/>
                        <rect x="64" y="54" width="36" height="46" fill="#3f6212" opacity="0.65"/>
                        <rect x="0" y="68" width="44" height="32" fill="#ea580c" opacity="0.45"/>
                        <path d="M12 18 L28 32 M78 12 L64 28 M18 82 L36 64 M72 86 L56 68 M6 54 L94 42" stroke="#18181b" stroke-width="1.2" opacity="0.55"/>
                        <circle cx="76" cy="76" r="10" fill="none" stroke="#18181b" stroke-width="1.2" opacity="0.5"/>
                        <circle cx="76" cy="76" r="4" fill="none" stroke="#18181b" stroke-width="1.2" opacity="0.5"/>
                        <path d="M36 0 L68 0 L62 16 L54 24 L42 22 Z" fill="#ffffff" stroke="#09090b" stroke-width="2.2"/>
                        <path d="M22 44 L24 22 L34 28 L42 18 L54 22 L64 16 L74 28 L78 46 C78 68 62 82 50 82 C36 82 22 68 22 44 Z" fill="#ffffff" stroke="#09090b" stroke-width="2.5" stroke-linejoin="round"/>
                        <ellipse cx="44" cy="48" rx="4.5" ry="6" fill="#ffffff" stroke="#09090b" stroke-width="2.2"/>
                        <ellipse cx="62" cy="46" rx="4" ry="5.5" fill="#ffffff" stroke="#09090b" stroke-width="2.2"/>
                        <circle cx="53" cy="34" r="2.2" fill="none" stroke="#09090b" stroke-width="2"/>
                        <path d="M22 88 Q50 84 78 88" fill="none" stroke="#ffffff" stroke-width="3.5" stroke-linecap="round"/>
                    `;
                    break;
                case 'kanade_film':
                case 'kanade_doodle':
                    artwork = `
                        <rect x="0" y="0" width="100" height="100" fill="#ffffff"/>
                        <path d="M14 44 C24 28 38 22 48 26" fill="none" stroke="#09090b" stroke-width="4.5" stroke-linecap="round"/>
                        <path d="M58 24 C70 26 80 34 86 44" fill="none" stroke="#09090b" stroke-width="4.5" stroke-linecap="round"/>
                        <ellipse cx="34" cy="42" rx="6.5" ry="9" transform="rotate(-12 34 42)" fill="none" stroke="#09090b" stroke-width="4.5"/>
                        <ellipse cx="68" cy="46" rx="6" ry="8" transform="rotate(10 68 46)" fill="none" stroke="#09090b" stroke-width="4.5"/>
                        <path d="M39 66 C44 58 60 56 64 64 C66 69 56 75 44 74 C38 74 37 69 39 66 Z" fill="none" stroke="#09090b" stroke-width="4.8" stroke-linejoin="round"/>
                    `;
                    break;
                case 'shiina_mirin_glitch':
                case 'shiina_mirin':
                    artwork = `
                        <rect x="0" y="0" width="100" height="100" fill="#0f3443"/>
                        <rect x="26" y="22" width="38" height="6" fill="#ec4899" opacity="0.85"/>
                        <rect x="34" y="25" width="22" height="4" fill="#fb923c"/>
                        <rect x="14" y="42" width="72" height="9" fill="#db2777" opacity="0.8"/>
                        <rect x="46" y="44" width="36" height="5" fill="#f59e0b"/>
                        <rect x="18" y="60" width="54" height="7" fill="#be185d" opacity="0.85"/>
                        <rect x="22" y="62" width="24" height="4" fill="#fbbf24"/>
                        <polygon points="10,74 38,76 28,96 14,92" fill="#db2777" opacity="0.8"/>
                    `;
                    break;
                case 'hachi_eye':
                    artwork = `
                        <circle cx="50" cy="50" r="46" fill="#ea431e"/>
                        <path d="M24 34 H40 V39 H29 V47 H38 V52 H29 V61 H40 V66 H24 Z" fill="#f5ead6"/>
                        <path d="M41 34 H47 L52 47 L57 34 H63 L55 52 V66 H49 V52 Z" fill="#f5ead6"/>
                        <path d="M62 34 H78 V39 H67 V47 H76 V52 H67 V61 H78 V66 H62 Z" fill="#f5ead6"/>
                    `;
                    break;
                case 'wowaka_girl':
                    artwork = `
                        <circle cx="50" cy="50" r="46" fill="#ffffff"/>
                        <circle cx="48" cy="25" r="7.5" fill="#09090b"/>
                        <path d="M42 25 C41 19 46 16 52 17 C56 18 57 23 55 28 Z" fill="#09090b"/>
                        <path d="M46 32 L53 33 L58 56 L40 56 L45 38 Z" fill="#09090b"/>
                        <path d="M43 56 L38 78 L30 79 L30 81 L41 81 L46 58 Z" fill="#09090b"/>
                        <path d="M51 56 L50 80 L44 82 L44 84 L54 83 L56 56 Z" fill="#09090b"/>
                    `;
                    break;
                case 'deco27_logo':
                    artwork = `
                        <rect x="0" y="0" width="100" height="100" fill="#ffffff"/>
                        <circle cx="50" cy="50" r="42" fill="#09090b"/>
                        <circle cx="50" cy="50" r="29" fill="#ffffff"/>
                        <circle cx="50" cy="50" r="24" fill="none" stroke="#09090b" stroke-width="3.2" stroke-dasharray="122 30" stroke-dashoffset="-14" stroke-linecap="round"/>
                        <text x="29" y="59" fill="#09090b" font-size="26" font-weight="900" font-family="Arial Black, sans-serif" letter-spacing="-1.5">27</text>
                        <path d="M71 19 V32 M65.5 22.5 L76.5 28.5 M76.5 22.5 L65.5 28.5" stroke="#ffffff" stroke-width="3.8" stroke-linecap="round"/>
                    `;
                    break;
                case 'jin_boy':
                    artwork = `
                        <rect x="0" y="0" width="100" height="100" fill="#f8fafc"/>
                        <circle cx="24" cy="24" r="14" fill="none" stroke="#cbd5e1" stroke-width="4"/>
                        <circle cx="76" cy="24" r="14" fill="none" stroke="#cbd5e1" stroke-width="4"/>
                        <path d="M26 96 L32 58 L68 58 L74 96 Z" fill="#2dd4bf" stroke="#0f766e" stroke-width="1.5"/>
                        <polygon points="40,58 60,58 50,78" fill="#e2e8f0"/>
                        <rect x="20" y="34" width="6" height="22" rx="2" fill="#fde6d8" stroke="#64748b" stroke-width="1"/>
                        <rect x="74" y="34" width="6" height="22" rx="2" fill="#fde6d8" stroke="#64748b" stroke-width="1"/>
                        <rect x="33" y="48" width="9" height="12" rx="4" fill="#18181b" stroke="#dc2626" stroke-width="1.5"/>
                        <rect x="58" y="48" width="9" height="12" rx="4" fill="#18181b" stroke="#dc2626" stroke-width="1.5"/>
                        <circle cx="50" cy="36" r="13" fill="#fde6d8"/>
                        <path d="M36 28 Q50 24 64 28 L62 36 Q50 32 38 36 Z" fill="#ffffff" stroke="#94a3b8" stroke-width="1"/>
                        <rect x="41" y="32" width="7" height="7" fill="#dc2626"/>
                        <path d="M32 32 C32 16 68 16 68 32 L62 24 L50 22 L38 24 Z" fill="#f8fafc" stroke="#94a3b8" stroke-width="1"/>
                        <path d="M46 42 Q50 46 54 42" fill="none" stroke="#9f1239" stroke-width="1.5"/>
                    `;
                    break;
                case 'kemu_portrait':
                    artwork = `
                        <rect x="0" y="0" width="100" height="100" fill="#1e293b"/>
                        <rect x="0" y="0" width="38" height="100" fill="#f8fafc" opacity="0.85"/>
                        <polygon points="0,78 24,54 24,100 0,100" fill="#cbd5e1"/>
                        <polygon points="12,92 36,68 36,100 12,100" fill="#94a3b8"/>
                        <path d="M24 98 C28 74 36 58 46 52 L66 62 L74 98 Z" fill="#09090b"/>
                        <path d="M36 54 L26 74 L36 78 L46 62 Z" fill="#e2c7b3"/>
                        <path d="M32 32 C30 20 42 14 52 16 C62 18 66 28 62 42 L56 34 L48 36 L40 30 Z" fill="#09090b"/>
                        <ellipse cx="46" cy="36" rx="9" ry="11" fill="#ebd2c0"/>
                        <circle cx="43" cy="35" r="1.8" fill="#09090b"/>
                        <circle cx="51" cy="35" r="1.8" fill="#09090b"/>
                    `;
                    break;
                case 'mitchie_m_logo':
                    artwork = `
                        <rect x="0" y="0" width="100" height="100" fill="#f43f7a"/>
                        <text x="50" y="34" text-anchor="middle" fill="#ffffff" font-size="16" font-weight="900" font-family="Impact, Arial Black, sans-serif" letter-spacing="0.5">MITCHIE</text>
                        <polygon points="14,84 24,38 42,38 50,64 58,38 76,38 86,84 68,84 64,58 50,84 36,58 32,84" fill="#ffffff"/>
                    `;
                    break;
                default:
                    artwork = `
                        <rect x="22" y="42" width="14" height="36" rx="2" fill="#ffffff" opacity="0.8"/>
                        <rect x="40" y="24" width="18" height="54" rx="2" fill="#ffffff"/>
                        <rect x="62" y="34" width="16" height="44" rx="2" fill="${a}"/>
                        <circle cx="28" cy="26" r="5" fill="#fde047"/>
                    `;
                    break;
            }

            return `
                <div class="${sizeClass} rounded-2xl flex items-center justify-center shadow-lg relative overflow-hidden shrink-0 border-2 border-white/25" style="background: linear-gradient(135deg, ${c}, #0f172a);">
                    <svg viewBox="0 0 100 100" class="w-full h-full drop-shadow">
                        <circle cx="50" cy="50" r="44" fill="none" stroke="rgba(255,255,255,0.15)" stroke-width="1.5" stroke-dasharray="4 4"/>
                        ${artwork}
                    </svg>
                </div>
            `;
        }

        function drawSingleCreator(excludeInBatch = []) {
            let filteredPool = CREATORS_MASTER.filter(c => !excludeInBatch.includes(c.id) && !recentDrawnIds.includes(c.id));
            if (filteredPool.length === 0) filteredPool = CREATORS_MASTER.filter(c => !excludeInBatch.includes(c.id));
            if (filteredPool.length === 0) filteredPool = CREATORS_MASTER;
            const chosen = filteredPool[Math.floor(Math.random() * filteredPool.length)];
            recentDrawnIds.push(chosen.id);
            if (recentDrawnIds.length > 6) recentDrawnIds.shift();
            return chosen;
        }

        function pullFreeTenGacha() {
            if (isAnimating || hasUsedFreeTen) return;
            playSfx('gacha_start');
            hasUsedFreeTen = true;
            runGachaSequence(10, 0);
        }

        function pullGacha(count = 1) {
            if (isAnimating) return;
            const cost = count === 5 ? 500 : 100;
            if (coins < cost) {
                playSfx('defeat');
                showToast(`コインが足りません（必要：${cost}コイン）。ストーリー編で獲得しましょう！`);
                return;
            }
            playSfx('gacha_start');
            runGachaSequence(count, cost);
        }

        function runGachaSequence(count, cost) {
            isAnimating = true;
            coins = Math.max(0, coins - cost);

            document.getElementById('top-view').classList.add('hidden');
            document.getElementById('result-view').classList.add('hidden');
            document.getElementById('free-ten-banner').classList.add('hidden');
            document.getElementById('gacha-controls').classList.add('opacity-50', 'pointer-events-none');

            const animView = document.getElementById('animation-view');
            animView.classList.remove('hidden');

            const rouletteNameEl = document.getElementById('roulette-name');
            const rouletteInterval = setInterval(() => {
                const randomCreator = CREATORS_MASTER[Math.floor(Math.random() * CREATORS_MASTER.length)];
                rouletteNameEl.textContent = randomCreator.name;
                playSfx('tick');
            }, 70);

            const results = [];
            const batchIds = [];
            const newlyUnlocked = [];

            for (let i = 0; i < count; i++) {
                const creator = drawSingleCreator(batchIds);
                batchIds.push(creator.id);
                const isNew = !collectedIds.has(creator.id);
                if (isNew) {
                    newlyUnlocked.push(creator.id);
                    if (!cardLevels[creator.id]) cardLevels[creator.id] = 1;
                }
                results.push({ creator, isNew });
            }

            newlyUnlocked.forEach(id => collectedIds.add(id));
            ensureDeckValid();
            saveCollection();
            currentResults = results;

            setTimeout(() => {
                clearInterval(rouletteInterval);
                animView.classList.add('hidden');
                renderResults(results);
                playSfx('gacha_reveal');

                document.getElementById('result-view').classList.remove('hidden');
                document.getElementById('gacha-controls').classList.remove('opacity-50', 'pointer-events-none');
                updateEconomyUI();
                isAnimating = false;
            }, 1200);
        }

        function createCreatorCardHTML(creator, isNew = false) {
            const lv = cardLevels[creator.id] || 1;
            const spec = getBattleSpec(creator, lv);
            const ytUrl = `https://www.youtube.com/results?search_query=${encodeURIComponent(creator.youtube_query)}`;
            const nicoUrl = `https://www.nicovideo.jp/search/${encodeURIComponent(creator.niconico_query)}`;
            const xUrl = `https://x.com/${creator.twitter_handle}`;

            const songsHtml = creator.representative_songs.map(song => {
                const songYtUrl = `https://www.youtube.com/results?search_query=${encodeURIComponent(creator.name + ' ' + song)}`;
                return `
                    <a href="${songYtUrl}" target="_blank" rel="noopener noreferrer" 
                       class="flex items-center justify-between px-3 py-1.5 rounded-xl bg-slate-950/60 hover:bg-slate-800 border border-slate-700/60 text-xs text-slate-200 hover:text-miku transition group">
                        <span class="flex items-center gap-2 truncate">
                            <i class="fa-solid fa-music text-miku/80 group-hover:scale-110 transition"></i>
                            <span class="truncate font-semibold">${song}</span>
                        </span>
                        <i class="fa-solid fa-arrow-up-right-from-square text-[10px] text-slate-500 group-hover:text-miku shrink-0 ml-2"></i>
                    </a>
                `;
            }).join('');

            return `
                <div class="creator-card rounded-3xl p-5 text-left animate-pop-in relative overflow-hidden flex flex-col justify-between h-full">
                    <div>
                        <div class="flex items-center justify-between mb-3">
                            <div class="flex items-center gap-2">
                                <span class="px-2.5 py-0.5 rounded-full bg-miku/15 border border-miku/30 text-miku text-[11px] font-bold">
                                    Lv.${lv}/50
                                </span>
                                ${isNew ? '<span class="px-2 py-0.5 rounded-full bg-rose-500 text-white text-[10px] font-black animate-pulse">NEW!</span>' : ''}
                            </div>
                            <span class="text-xs font-bold text-slate-400">@${creator.twitter_handle}</span>
                        </div>

                        <div class="flex items-center gap-3.5 mb-4">
                            ${generateCreatorIllustration(creator, "w-20 h-20")}
                            <div class="min-w-0">
                                <h3 class="text-lg sm:text-xl font-black text-white truncate">${creator.name}</h3>
                                <p class="text-xs text-miku font-bold mt-1 leading-snug">${creator.tag}</p>
                            </div>
                        </div>

                        <div class="bg-slate-950/60 border border-slate-800 rounded-2xl p-3 mb-4 text-[11px] space-y-1.5">
                            <div class="grid grid-cols-5 gap-1 text-center font-black">
                                <div class="bg-slate-900 rounded-lg py-1 text-emerald-300">HP ${spec.maxHp}</div>
                                <div class="bg-slate-900 rounded-lg py-1 text-indigo-300">MP ${spec.maxMp}</div>
                                <div class="bg-slate-900 rounded-lg py-1 text-rose-300">ATK ${spec.atk}</div>
                                <div class="bg-slate-900 rounded-lg py-1 text-sky-300">DEF ${spec.def}</div>
                                <div class="bg-slate-900 rounded-lg py-1 text-amber-300">SPD ${spec.spd}%</div>
                            </div>
                            <div class="text-slate-300">
                                <span class="text-miku font-bold">技1:</span> ${spec.skills[0].name}（${spec.skills[0].desc}）
                            </div>
                            <div class="text-slate-300">
                                <span class="text-pink-400 font-bold">技2 [${spec.skills[1].consumeAllMp ? 'MP全消費' : 'MP' + spec.skills[1].mpCost}]:</span> ${spec.skills[1].name}（${spec.skills[1].desc}）
                            </div>
                            <div class="text-amber-300/90">
                                <span class="font-bold">固有:</span> ${spec.passive.name}（${spec.passive.desc}）
                            </div>
                        </div>

                        <div class="mb-4">
                            <p class="text-[11px] font-bold text-slate-400 mb-1.5 flex items-center gap-1.5">
                                <i class="fa-solid fa-headphones text-miku"></i>代表曲
                            </p>
                            <div class="space-y-1">${songsHtml}</div>
                        </div>
                    </div>

                    <div class="grid grid-cols-3 gap-2 pt-3 border-t border-slate-700/60">
                        <a href="${ytUrl}" target="_blank" rel="noopener noreferrer" class="py-2 px-2 rounded-xl bg-rose-600/20 hover:bg-rose-600 text-rose-400 hover:text-white border border-rose-500/30 text-xs font-bold flex items-center justify-center gap-1.5 transition">
                            <i class="fa-brands fa-youtube"></i><span>YouTube</span>
                        </a>
                        <a href="${nicoUrl}" target="_blank" rel="noopener noreferrer" class="py-2 px-2 rounded-xl bg-slate-700/40 hover:bg-slate-600 text-slate-200 hover:text-white border border-slate-600/50 text-xs font-bold flex items-center justify-center gap-1.5 transition">
                            <i class="fa-solid fa-tv"></i><span>ニコニコ</span>
                        </a>
                        <a href="${xUrl}" target="_blank" rel="noopener noreferrer" class="py-2 px-2 rounded-xl bg-sky-500/15 hover:bg-sky-500 text-sky-400 hover:text-white border border-sky-500/30 text-xs font-bold flex items-center justify-center gap-1.5 transition">
                            <i class="fa-brands fa-x-twitter"></i><span>X</span>
                        </a>
                    </div>
                </div>
            `;
        }

        function renderResults(results) {
            const singleContainer = document.getElementById('single-result-container');
            const multiContainer = document.getElementById('multi-result-container');

            if (results.length === 1) {
                multiContainer.classList.add('hidden');
                singleContainer.classList.remove('hidden');
                singleContainer.innerHTML = createCreatorCardHTML(results[0].creator, results[0].isNew);
            } else {
                singleContainer.classList.add('hidden');
                multiContainer.classList.remove('hidden');
                multiContainer.innerHTML = results.map(r => createCreatorCardHTML(r.creator, r.isNew)).join('');
            }
        }

        function buildShareText() {
            if (currentResults.length === 0) return "";
            if (currentResults.length === 1) {
                const c = currentResults[0].creator;
                return `【ボカロPガチャ】\n私の運命のボカロPは『${c.name}』でした！\n代表曲：${c.representative_songs[0]}\n図鑑コンプ率：${collectedIds.size}/${CREATORS_MASTER.length}人\n\n#ボカロPガチャ #VOCALOID`;
            } else {
                const names = currentResults.map(r => `・${r.creator.name}`).join('\n');
                return `【ボカロPガチャ ${currentResults.length}連結果】\n${names}\n\n図鑑コンプ率：${collectedIds.size}/${CREATORS_MASTER.length}人\n#ボカロPガチャ #VOCALOID`;
            }
        }

        function shareOnX() {
            const text = buildShareText();
            if (!text) return;
            window.open(`https://twitter.com/intent/tweet?text=${encodeURIComponent(text)}`, '_blank', 'noopener,noreferrer');
        }

        function copyResultText() {
            const text = buildShareText();
            if (!text) return;
            const textarea = document.createElement('textarea');
            textarea.value = text;
            textarea.style.position = 'fixed';
            textarea.style.opacity = '0';
            document.body.appendChild(textarea);
            textarea.select();
            try {
                document.execCommand('copy');
                showToast('ガチャ結果をクリップボードにコピーしました！');
            } catch (err) {
                showToast('コピーに失敗しました');
            }
            document.body.removeChild(textarea);
        }

        function showToast(msg) {
            const toast = document.getElementById('toast');
            document.getElementById('toast-message').textContent = msg;
            toast.classList.remove('hidden');
            toast.classList.add('toast-enter');
            setTimeout(() => {
                toast.classList.add('hidden');
                toast.classList.remove('toast-enter');
            }, 2800);
        }

        function updateCollectionUI() {
            const total = CREATORS_MASTER.length;
            const count = collectedIds.size;
            const percent = Math.round((count / total) * 100);

            document.getElementById('header-collection-badge').textContent = `${count}/${total}`;
            document.getElementById('collection-progress-text').textContent = `${count} / ${total} (${percent}%)`;
            document.getElementById('collection-progress-bar').style.width = `${percent}%`;

            const grid = document.getElementById('collection-grid');
            grid.innerHTML = CREATORS_MASTER.map(creator => {
                const isUnlocked = collectedIds.has(creator.id);
                if (isUnlocked) {
                    const lv = cardLevels[creator.id] || 1;
                    return `
                        <div onclick="openDetailModal('${creator.id}')" class="bg-slate-800/90 hover:bg-slate-700/90 border border-slate-700 hover:border-miku/60 rounded-2xl p-3 flex flex-col items-center text-center cursor-pointer transition transform hover:-translate-y-1">
                            <div class="mb-2">${generateCreatorIllustration(creator, "w-14 h-14")}</div>
                            <p class="text-xs font-bold text-white line-clamp-1">${creator.name}</p>
                            <p class="text-[10px] text-miku font-bold mt-0.5">Lv.${lv}/50</p>
                        </div>
                    `;
                } else {
                    return `
                        <div class="bg-slate-950/60 border border-slate-800/80 rounded-2xl p-3 flex flex-col items-center justify-center text-center opacity-60">
                            <div class="w-14 h-14 rounded-2xl bg-slate-900 border border-slate-800 flex items-center justify-center text-slate-600 text-lg mb-2">
                                <i class="fa-solid fa-question"></i>
                            </div>
                            <p class="text-xs font-bold text-slate-600">未発見</p>
                            <p class="text-[10px] text-slate-700 mt-0.5">???</p>
                        </div>
                    `;
                }
            }).join('');
        }

        function openCollectionModal() { updateCollectionUI(); document.getElementById('collection-modal').classList.remove('hidden'); }
        function closeCollectionModal() { document.getElementById('collection-modal').classList.add('hidden'); }
        function openDetailModal(creatorId) {
            const creator = CREATORS_MASTER.find(c => c.id === creatorId);
            if (!creator) return;
            document.getElementById('detail-card-container').innerHTML = createCreatorCardHTML(creator, false);
            document.getElementById('detail-modal').classList.remove('hidden');
        }
        function closeDetailModal() { document.getElementById('detail-modal').classList.add('hidden'); }
        function openInfoModal() { document.getElementById('info-modal').classList.remove('hidden'); }
        function closeInfoModal() { document.getElementById('info-modal').classList.add('hidden'); }
        function confirmResetCollection() { document.getElementById('confirm-modal').classList.remove('hidden'); }
        function closeConfirmModal() { document.getElementById('confirm-modal').classList.add('hidden'); }
        function executeResetCollection() {
            collectedIds.clear();
            cardLevels = {};
            deckIds = [];
            coins = 0;
            hasUsedFreeTen = false;
            clearedStages.clear();
            battleState = null;
            saveCollection();
            closeConfirmModal();
            showToast('セーブデータをリセットしました');
        }

        /**
         * 4. デッキ編成＆Lv.50レベルアップ管理
         */
        function openDeckModal() {
            renderDeckModal();
            document.getElementById('deck-modal').classList.remove('hidden');
        }
        function closeDeckModal() {
            document.getElementById('deck-modal').classList.add('hidden');
            renderStageSelect();
        }

        function toggleDeckMember(creatorId) {
            const idx = deckIds.indexOf(creatorId);
            if (idx >= 0) {
                if (deckIds.length <= 1) {
                    showToast('最低1枚は編成する必要があります');
                    return;
                }
                deckIds.splice(idx, 1);
            } else {
                if (deckIds.length >= 4) {
                    showToast('デッキは最大4枚までです');
                    return;
                }
                deckIds.push(creatorId);
            }
            saveCollection();
            renderDeckModal();
        }

        function levelUpCard(creatorId) {
            const currentLv = cardLevels[creatorId] || 1;
            if (currentLv >= 50) {
                showToast('すでに最大レベル（Lv.50）です！');
                return;
            }
            const cost = getLevelUpCost(currentLv);
            if (coins < cost) {
                playSfx('defeat');
                showToast(`コインが足りません（必要：${cost}コイン）`);
                return;
            }
            coins -= cost;
            cardLevels[creatorId] = currentLv + 1;
            saveCollection();
            renderDeckModal();
            playSfx('levelup');
            showToast(`Lv.${currentLv + 1} にアップしました！`);
        }

        function renderDeckModal() {
            const body = document.getElementById('deck-modal-body');
            if (collectedIds.size === 0) {
                body.innerHTML = `<p class="text-center text-slate-400 py-8 text-sm">まだカードがありません。ガチャでボカロPを獲得してください！</p>`;
                return;
            }

            const ownedList = CREATORS_MASTER.filter(c => collectedIds.has(c.id));
            body.innerHTML = `
                <div class="flex items-center justify-between bg-slate-800/60 px-4 py-2.5 rounded-2xl text-xs">
                    <span class="text-slate-300 font-bold">編成中：<span class="text-miku">${deckIds.length} / 4 枚</span>（前衛2枚・後衛2枚）</span>
                    <span class="text-amber-300 font-black"><i class="fa-solid fa-coins mr-1"></i>${coins.toLocaleString()}</span>
                </div>
                <div class="grid grid-cols-1 sm:grid-cols-2 gap-3">
                    ${ownedList.map(c => {
                        const lv = cardLevels[c.id] || 1;
                        const spec = getBattleSpec(c, lv);
                        const slotIdx = deckIds.indexOf(c.id);
                        const isEquipped = slotIdx >= 0;
                        const roleLabel = slotIdx === 0 || slotIdx === 1 ? '前衛' : (slotIdx >= 2 ? '後衛' : '');
                        const lvCost = getLevelUpCost(lv);
                        return `
                            <div class="bg-slate-800/80 border ${isEquipped ? 'border-miku' : 'border-slate-700'} rounded-2xl p-3 flex flex-col justify-between gap-2.5">
                                <div class="flex items-center gap-3">
                                    ${generateCreatorIllustration(c, "w-14 h-14")}
                                    <div class="min-w-0 flex-grow">
                                        <div class="flex items-center justify-between gap-1">
                                            <span class="font-black text-sm text-white truncate">${c.name}</span>
                                            <span class="text-xs font-black text-miku shrink-0">Lv.${lv}/50</span>
                                        </div>
                                        <p class="text-[11px] text-slate-300 mt-0.5">HP ${spec.maxHp} / ATK ${spec.atk} / DEF ${spec.def} / SPD ${spec.spd}%</p>
                                        <p class="text-[10px] text-amber-300/90 truncate">固有: ${spec.passive.name}</p>
                                    </div>
                                </div>
                                <div class="flex items-center justify-between gap-2 pt-2 border-t border-slate-700/60">
                                    <button onclick="toggleDeckMember('${c.id}')" class="px-3 py-1.5 rounded-xl text-xs font-black transition cursor-pointer ${isEquipped ? 'bg-miku text-slate-950' : 'bg-slate-900 hover:bg-slate-700 text-slate-200 border border-slate-600'}">
                                        ${isEquipped ? `${roleLabel}編成中（外す）` : 'デッキに入れる'}
                                    </button>
                                    ${lv < 50 ? `
                                        <button onclick="levelUpCard('${c.id}')" class="px-3 py-1.5 rounded-xl text-xs font-black bg-amber-500/20 hover:bg-amber-500 text-amber-300 hover:text-slate-950 border border-amber-400/40 transition cursor-pointer">
                                            LvUP (${lvCost}c)
                                        </button>
                                    ` : `<span class="text-xs font-black text-amber-300">MAX Lv.50</span>`}
                                </div>
                            </div>
                        `;
                    }).join('')}
                </div>
            `;
        }

        /**
         * 5. ストーリー編（全20ステージ・順番解放・1画面バトル）
         */
        function isStageUnlocked(stageNum) {
            if (stageNum === 1) return true;
            return clearedStages.has(stageNum - 1);
        }

        function renderStageSelect() {
            const previewGrid = document.getElementById('deck-preview-grid');
            if (previewGrid) {
                const slots = [0, 1, 2, 3].map(idx => {
                    const id = deckIds[idx];
                    const role = idx < 2 ? '前衛' : '後衛';
                    if (!id) {
                        return `<div onclick="openDeckModal()" class="bg-slate-950/60 border border-dashed border-slate-700 rounded-2xl p-3 flex flex-col items-center justify-center text-center cursor-pointer hover:border-miku/50">
                            <span class="text-[10px] font-black text-slate-500 mb-1">${role}</span>
                            <span class="text-xs font-bold text-slate-500">+ 未編成</span>
                        </div>`;
                    }
                    const c = CREATORS_MASTER.find(item => item.id === id);
                    const lv = cardLevels[id] || 1;
                    return `<div onclick="openDeckModal()" class="bg-slate-800/80 border border-slate-700 rounded-2xl p-2.5 flex items-center gap-2.5 cursor-pointer hover:border-miku/60">
                        ${generateCreatorIllustration(c, "w-11 h-11")}
                        <div class="min-w-0">
                            <span class="text-[10px] font-black px-1.5 py-0.5 rounded bg-miku/20 text-miku">${role}</span>
                            <p class="text-xs font-black text-white truncate mt-0.5">${c.name}</p>
                            <p class="text-[10px] text-slate-400">Lv.${lv}</p>
                        </div>
                    </div>`;
                });
                previewGrid.innerHTML = slots.join('');
            }

            const grid = document.getElementById('stage-list-grid');
            if (!grid) return;

            grid.innerHTML = STAGES_MASTER.map(st => {
                const unlocked = isStageUnlocked(st.stage);
                const cleared = clearedStages.has(st.stage);
                const reward = cleared ? st.repeatReward : st.firstReward;

                return `
                    <div class="rounded-2xl p-4 border flex flex-col justify-between gap-3 ${unlocked ? 'bg-slate-900/90 border-slate-700 hover:border-miku/70' : 'bg-slate-950/50 border-slate-800/70 opacity-60'}">
                        <div>
                            <div class="flex items-center justify-between mb-1">
                                <span class="text-xs font-black ${unlocked ? 'text-miku' : 'text-slate-500'}">STAGE ${st.stage}</span>
                                ${cleared ? '<span class="text-[10px] font-black px-2 py-0.5 rounded-full bg-emerald-500/20 text-emerald-300">CLEAR</span>' : (!unlocked ? '<i class="fa-solid fa-lock text-slate-600 text-xs"></i>' : '')}
                            </div>
                            <h4 class="text-sm font-black text-white line-clamp-1">${st.title}</h4>
                            <p class="text-[11px] text-slate-400 mt-1">
                                敵：${st.enemies.map(e => e.name).join(' / ')}
                            </p>
                        </div>
                        <div class="flex items-center justify-between pt-2 border-t border-slate-800">
                            <span class="text-xs font-black text-amber-300">
                                <i class="fa-solid fa-coins mr-1"></i>+${reward}
                            </span>
                            <button ${unlocked ? `onclick="startStageBattle(${st.stage})"` : 'disabled'} class="px-3 py-1.5 rounded-xl text-xs font-black transition ${unlocked ? 'bg-miku hover:bg-teal-300 text-slate-950 cursor-pointer' : 'bg-slate-800 text-slate-600 cursor-not-allowed'}">
                                ${unlocked ? '挑戦' : '未解放'}
                            </button>
                        </div>
                    </div>
                `;
            }).join('');
        }

        function startStageBattle(stageNum) {
            ensureDeckValid();
            if (deckIds.length === 0) {
                showToast('まずはガチャでボカロPを獲得してください！');
                switchMode('gacha');
                return;
            }
            playSfx('gacha_start');

            const stageDef = STAGES_MASTER.find(s => s.stage === stageNum);
            const party = deckIds.map((id, idx) => {
                const creator = CREATORS_MASTER.find(c => c.id === id);
                const spec = getBattleSpec(creator, cardLevels[id] || 1);
                return {
                    uid: `${id}_${idx}`,
                    creator,
                    level: spec.level,
                    hp: spec.maxHp,
                    maxHp: spec.maxHp,
                    prevTurnHp: spec.maxHp,
                    mp: spec.maxMp,
                    maxMp: spec.maxMp,
                    atk: spec.atk,
                    bonusAtk: 0,
                    def: spec.def,
                    bonusDef: 0,
                    spd: spec.spd,
                    passive: spec.passive,
                    skills: spec.skills,
                    acted: false,
                    stunTurns: 0,
                    paralyzeTurns: 0,
                    skillSealedTurns: 0,
                    debuffImmuneTurns: 0,
                    tempAtkMult: 1,
                    tempAtkMultTurns: 0,
                    fireEnchanted: false,
                    allStatsBoosted: false,
                    doomerActive: false,
                    brainrotUses: 0,
                    sinStacks: 0,
                    doomCountdown: 0,
                    pinchHealedUsed: false,
                    revivedUsed: false,
                    endureUsed: false
                };
            });

            battleState = {
                stageDef,
                turn: 1,
                party,
                enemies: stageDef.enemies.map((e, i) => ({
                    uid: `enemy_${i}`,
                    name: e.name,
                    hp: e.maxHp,
                    maxHp: e.maxHp,
                    atk: e.atk,
                    def: Math.max(0, e.def),
                    defDown: 0,
                    spd: e.spd,
                    accDown: 0,
                    burnTurns: 0,
                    decDotTurns: 0,
                    decDotPct: 0.03,
                    meltDotTurns: 0,
                    meltDotPct: 0.03,
                    meltDotLabel: "メルト",
                    brainwashTurns: 0,
                    brainwashChance: 50,
                    stunTurns: 0,
                    paralyzeTurns: 0,
                    skillSealedTurns: 0
                })),
                logs: [`Stage ${stageNum}「${stageDef.title}」開始！`],
                busy: false
            };

            applyTurnStartPassives();
            document.getElementById('stage-select-view').classList.add('hidden');
            document.getElementById('battle-arena-view').classList.remove('hidden');
            renderBattleArena();
        }

        function exitBattleToStages() {
            battleState = null;
            closeSkillPopup();
            document.getElementById('battle-arena-view').classList.add('hidden');
            document.getElementById('stage-select-view').classList.remove('hidden');
            renderStageSelect();
        }

        function pushBattleLog(msg) {
            if (!battleState) return;
            battleState.logs.unshift(msg);
            if (battleState.logs.length > 35) battleState.logs.pop();
        }

        function applyTurnStartPassives() {
            if (!battleState) return;
            battleState.party.forEach(u => {
                if (u.hp <= 0) return;
                u.prevTurnHp = u.hp;
                if (u.debuffImmuneTurns > 0) {
                    u.debuffImmuneTurns -= 1;
                }
                if (u.tempAtkMultTurns > 0) {
                    u.tempAtkMultTurns -= 1;
                    if (u.tempAtkMultTurns <= 0) {
                        u.tempAtkMult = 1;
                    }
                }
                if (u.skillSealedTurns > 0) {
                    u.skillSealedTurns -= 1;
                }
                if (u.stunTurns > 0) {
                    if (u.debuffImmuneTurns > 0) {
                        u.stunTurns = 0;
                        u.acted = false;
                        pushBattleLog(`🛡️ ${u.creator.name} はデバフ無効化で行動不能を弾いた！`);
                    } else {
                        u.acted = true;
                        pushBattleLog(`⚡ ${u.creator.name} は行動不能状態！（残り${u.stunTurns}ターン）`);
                        u.stunTurns -= 1;
                    }
                } else if (u.paralyzeTurns > 0) {
                    if (u.debuffImmuneTurns > 0) {
                        u.paralyzeTurns = 0;
                        u.acted = false;
                        pushBattleLog(`🛡️ ${u.creator.name} はデバフ無効化で麻痺を弾いた！`);
                    } else {
                        u.paralyzeTurns -= 1;
                        if (Math.random() < 0.25) {
                            u.acted = true;
                            pushBattleLog(`⚡ ${u.creator.name} は麻痺して体が動かず攻撃できない！（25%発動）`);
                        } else {
                            u.acted = false;
                        }
                    }
                } else {
                    u.acted = false;
                }
                if (u.passive && u.passive.type === 'turn_spd' && u.skillSealedTurns <= 0) {
                    if (Math.random() * 100 < u.passive.chance) {
                        u.spd = Math.min(45, u.spd + u.passive.spdGain);
                        pushBattleLog(`【${u.passive.name}】${u.creator.name}の速度+${u.passive.spdGain}%！`);
                    }
                }
                if (u.passive && u.passive.type === 'coinflip_all_stats' && u.skillSealedTurns <= 0) {
                    const ratio = u.passive.ratio || 0.50;
                    if (Math.random() < 0.5) {
                        const hpGain = Math.max(1, Math.round(u.maxHp * ratio));
                        u.maxHp += hpGain;
                        u.hp += hpGain;
                        u.maxMp += Math.max(1, Math.round(u.maxMp * ratio));
                        u.mp = Math.min(u.maxMp, u.mp + Math.max(1, Math.round(u.maxMp * ratio)));
                        u.atk = Math.max(1, Math.round(u.atk * (1 + ratio)));
                        u.def = Math.max(0, Math.round(u.def * (1 + ratio)));
                        u.spd = Math.min(65, Math.max(0, Math.round(u.spd * (1 + ratio) + 1)));
                        pushBattleLog(`🎲【${u.passive.name}】天国！${u.creator.name}の全ステータスが50%アップした！`);
                    } else {
                        const hpLoss = Math.max(1, Math.round(u.maxHp * ratio));
                        u.maxHp = Math.max(1, u.maxHp - hpLoss);
                        u.hp = Math.min(u.maxHp, Math.max(1, u.hp - hpLoss));
                        u.maxMp = Math.max(1, Math.round(u.maxMp * (1 - ratio)));
                        u.mp = Math.min(u.maxMp, u.mp);
                        u.atk = Math.max(1, Math.round(u.atk * (1 - ratio)));
                        u.def = Math.max(0, Math.round(u.def * (1 - ratio)));
                        u.spd = Math.max(0, Math.round(u.spd * (1 - ratio)));
                        pushBattleLog(`🎲【${u.passive.name}】地獄！${u.creator.name}の全ステータスが50%ダウンした！`);
                    }
                }
            });
        }

        function triggerAllyDeathReactions(deadUnit, partyList, enemyList, logFn) {
            if (!deadUnit) return;
            const skillActive = (deadUnit.skillSealedTurns || 0) <= 0;
            if (deadUnit.passive && deadUnit.passive.type === 'on_death_dot_pct' && skillActive) {
                const pct = deadUnit.passive.pct || 0.03;
                const turns = deadUnit.passive.turns || 99;
                const dotLabel = deadUnit.passive.label || deadUnit.passive.name;
                if (Array.isArray(enemyList)) {
                    enemyList.forEach(en => {
                        if (en && en.hp > 0) {
                            en.meltDotTurns = Math.max(en.meltDotTurns || 0, turns);
                            en.meltDotPct = pct;
                            en.meltDotLabel = dotLabel;
                        }
                    });
                }
                if (logFn) {
                    logFn(`👻【${deadUnit.passive.name}】${deadUnit.creator.name}が倒れ、相手のHPを毎ターン${Math.round(pct * 100)}%ずつ削る呪いを残した！`);
                }
            }
            if (deadUnit.passive && deadUnit.passive.type === 'on_death_def_down' && skillActive) {
                const down = deadUnit.passive.defDown || 5;
                if (Array.isArray(enemyList)) {
                    enemyList.forEach(en => {
                        if (en && en.hp > 0) {
                            if (en.defDown !== undefined) {
                                en.defDown += down;
                            } else if (en.bonusDef !== undefined) {
                                en.bonusDef -= down;
                            }
                        }
                    });
                }
                if (logFn) {
                    logFn(`💀【${deadUnit.passive.name}】零になっちゃてざまぁないね！${deadUnit.creator.name}が倒れ、相手の防御力が−${down}になった！`);
                }
            }
            if (Array.isArray(partyList)) {
                partyList.forEach(ally => {
                    if (!ally || ally.hp <= 0 || ally.uid === deadUnit.uid) return;
                    if ((ally.skillSealedTurns || 0) > 0) return;
                    if (ally.passive && ally.passive.type === 'ally_death_atk_boost') {
                        ally.tempAtkMult = ally.passive.mult || 1.5;
                        ally.tempAtkMultTurns = 1;
                        if (logFn) {
                            logFn(`🔥【${ally.passive.name}】味方が倒れた！${ally.creator.name}の攻撃力が1ターンのみ1.5倍になった！`);
                        }
                    }
                });
            }
        }

        function applyEndureOrReviveUnit(unit, logFn, partyList = null, enemyList = null) {
            if (!unit || unit.hp > 0) return false;
            const skillActive = (unit.skillSealedTurns || 0) <= 0;
            if (unit.passive && unit.passive.type === 'sell_a_friend_pair' && !unit.endureUsed && skillActive) {
                const pairList = Array.isArray(partyList) ? partyList.slice(0, 2) : [];
                const partner = pairList.find(u => u && u.uid !== unit.uid);
                if (partner && partner.hp > 0) {
                    unit.endureUsed = true;
                    unit.hp = 1;
                    playSfx('heal');
                    if (logFn) {
                        logFn(`🃏【${unit.passive.name}】相方が倒れていないため ${unit.creator.name} のHPが一度だけ1残った！`);
                    }
                    return true;
                }
            }
            if (unit.passive && unit.passive.type === 'endure_once' && !unit.endureUsed && skillActive) {
                unit.endureUsed = true;
                unit.hp = 1;
                playSfx('heal');
                if (logFn) {
                    logFn(`🛡️【${unit.passive.name}】${unit.creator.name}はHP1を残して1回生き残った！`);
                }
                return true;
            }
            if (unit.passive && unit.passive.type === 'revive_once' && !unit.revivedUsed && skillActive) {
                unit.revivedUsed = true;
                const ratio = unit.passive.boostRatio || 0.10;
                unit.maxHp = Math.max(1, Math.round(unit.maxHp * (1 + ratio)));
                unit.hp = unit.maxHp;
                unit.maxMp = Math.max(1, Math.round(unit.maxMp * (1 + ratio)));
                unit.mp = Math.min(unit.maxMp, unit.mp + 2);
                unit.atk = Math.round(unit.atk * (1 + ratio));
                unit.def = Math.round(unit.def * (1 + ratio));
                unit.spd = Math.min(50, Math.round(unit.spd * (1 + ratio) + 1));
                playSfx('levelup');
                if (logFn) {
                    logFn(`✨【${unit.passive.name}】${unit.creator.name}が全ステータス+10%で蘇生した！`);
                }
                return true;
            }
            if (unit.passive && unit.passive.type === 'maretu_rebirth' && !unit.revivedUsed && skillActive) {
                unit.revivedUsed = true;
                const down = unit.passive.downRatio || 0.15;
                unit.maxHp = Math.max(1, Math.round(unit.maxHp * (1 - down)));
                unit.hp = Math.max(1, Math.round(unit.maxHp * (unit.passive.hpRatio || 0.5)));
                unit.maxMp = Math.max(1, Math.round(unit.maxMp * (1 - down)));
                unit.mp = Math.min(unit.maxMp, unit.mp);
                unit.atk = Math.max(1, Math.round(unit.atk * (1 - down)));
                unit.def = Math.max(0, Math.round(unit.def * (1 - down)));
                unit.spd = Math.max(0, Math.round(unit.spd * (1 - down)));
                playSfx('levelup');
                if (logFn) {
                    logFn(`🩸【${unit.passive.name}】${unit.creator.name}が全ステータス15%ダウンしHP半分の状態で蘇生した！`);
                }
                return true;
            }
            triggerAllyDeathReactions(unit, partyList, enemyList, logFn);
            return false;
        }

        function checkReactivePassives() {
            if (!battleState) return;
            const anyEnemyHalfHp = battleState.enemies.some(e => e.hp > 0 && e.hp <= e.maxHp * 0.5);

            battleState.party.forEach(u => {
                if (u.hp <= 0) {
                    applyEndureOrReviveUnit(u, pushBattleLog, battleState.party, battleState.enemies);
                }
                if (u.hp <= 0 || u.skillSealedTurns > 0) return;

                if (u.passive && u.passive.type === 'doomer_hallucination' && !u.doomerActive) {
                    if (u.hp <= u.maxHp * 0.5) {
                        u.doomerActive = true;
                        const mult = u.passive.mult || 2;
                        u.maxHp *= mult;
                        u.hp *= mult;
                        u.maxMp *= mult;
                        u.mp = Math.min(u.maxMp, u.mp * mult);
                        u.atk *= mult;
                        u.def *= mult;
                        u.spd = Math.min(65, u.spd * mult);
                        playSfx('levelup');
                        pushBattleLog(`🌃【${u.passive.name}】HP半減！${u.creator.name}が夜の間に間に幻覚を見て全ステータスが2倍になった！（以後毎ターンHP5%減少）`);
                    }
                }

                if (u.passive && u.passive.type === 'pinch_heal_once' && !u.pinchHealedUsed) {
                    if (u.hp <= u.maxHp * u.passive.thresholdRatio) {
                        u.pinchHealedUsed = true;
                        const rec = Math.max(1, Math.round(u.maxHp * u.passive.healRatio));
                        u.hp = Math.min(u.maxHp, u.hp + rec);
                        playSfx('heal');
                        pushBattleLog(`【${u.passive.name}】${u.creator.name}の体力が10%以下になり、HPを50%（+${rec}）回復！`);
                    }
                }

                if (u.passive && u.passive.type === 'enemy_half_hp_all_up' && !u.allStatsBoosted && anyEnemyHalfHp) {
                    u.allStatsBoosted = true;
                    const ratio = u.passive.ratio || 0.10;
                    const hpGain = Math.max(1, Math.round(u.maxHp * ratio));
                    u.maxHp += hpGain;
                    u.hp += hpGain;
                    u.atk = Math.round(u.atk * (1 + ratio));
                    u.def = Math.round(u.def * (1 + ratio));
                    u.spd = Math.min(50, Math.round(u.spd * (1 + ratio) + 1));
                    playSfx('levelup');
                    pushBattleLog(`【${u.passive.name}】敵HP半減！${u.creator.name}の全ステータスが+10%アップ！`);
                }
            });
        }

        function getAliveEnemies() {
            return battleState ? battleState.enemies.filter(e => e.hp > 0) : [];
        }

        function getAliveParty() {
            return battleState ? battleState.party.filter(u => u.hp > 0) : [];
        }

        function getFrontlineUnits() {
            if (!battleState) return [];
            return battleState.party.slice(0, 2).filter(u => u.hp > 0);
        }

        function normalizeFrontlineIfNeeded() {
            if (!battleState) return;
            const alive = battleState.party.filter(u => u.hp > 0);
            const dead = battleState.party.filter(u => u.hp <= 0);
            battleState.party = [...alive, ...dead];
        }

        function swapPartySlot(idxA, idxB) {
            if (!battleState || battleState.busy) return;
            if (idxA === idxB || !battleState.party[idxA] || !battleState.party[idxB]) return;
            const temp = battleState.party[idxA];
            battleState.party[idxA] = battleState.party[idxB];
            battleState.party[idxB] = temp;
            pushBattleLog(`${battleState.party[idxA].creator.name} と ${battleState.party[idxB].creator.name} が交代！`);
            renderBattleArena();
        }

        function openSkillPopup(partyIndex) {
            if (!battleState || battleState.busy) return;
            const unit = battleState.party[partyIndex];
            if (!unit || unit.hp <= 0) return;

            const isFront = partyIndex < 2;
            const content = document.getElementById('skill-popup-content');

            content.innerHTML = `
                <div class="flex items-center justify-between mb-3">
                    <div class="flex items-center gap-3">
                        ${generateCreatorIllustration(unit.creator, "w-12 h-12")}
                        <div>
                            <h4 class="font-black text-white text-base">${unit.creator.name}（Lv.${unit.level}）</h4>
                            <p class="text-[11px] text-slate-400">HP ${unit.hp}/${unit.maxHp} | <span class="text-indigo-300 font-bold">MP ${unit.mp}/${unit.maxMp}</span> | ATK ${Math.round((unit.atk + unit.bonusAtk) * (unit.tempAtkMult || 1))} | DEF ${unit.def + unit.bonusDef}</p>
                        </div>
                    </div>
                    <button onclick="closeSkillPopup()" class="w-8 h-8 rounded-full bg-slate-800 hover:bg-slate-700 text-slate-400 hover:text-white cursor-pointer">
                        <i class="fa-solid fa-xmark"></i>
                    </button>
                </div>

                <div class="bg-slate-800/70 rounded-2xl p-2.5 mb-3 text-xs text-amber-300">
                    <span class="font-black">固有スキル：</span>${unit.passive.name}（${unit.passive.desc}）
                    ${unit.skillSealedTurns > 0 ? `<div class="text-rose-400 font-black mt-1">🚫 スキル無効化中（残り${unit.skillSealedTurns}ターン）</div>` : ''}
                </div>

                ${isFront ? `
                    <p class="text-xs font-black text-miku mb-2">発動する技を選択（${unit.acted ? '※このターン行動済み' : '行動可能'}）</p>
                    <div class="space-y-2 mb-3">
                        ${unit.skills.map((sk, sIdx) => {
                            const mpNeed = sIdx === 1 ? (sk.consumeAllMp ? 1 : (sk.mpCost || 0)) : 0;
                            const lackMp = unit.mp < mpNeed;
                            const disabled = unit.acted || lackMp;
                            const mpBadgeText = sk.consumeAllMp ? `MP全消費 (現在${unit.mp})` : `必要MP: ${mpNeed}`;
                            return `
                                <button ${disabled ? 'disabled' : `onclick="executePlayerSkill(${partyIndex}, ${sIdx})"`} class="w-full text-left p-3 rounded-2xl border transition ${disabled ? 'bg-slate-900 border-slate-800 opacity-50 cursor-not-allowed' : 'bg-slate-800 hover:bg-slate-700 border-miku/40 cursor-pointer'}">
                                    <div class="flex items-center justify-between gap-2">
                                        <span class="font-black text-sm text-white">${sk.name}</span>
                                        ${sIdx === 1 ? `<span class="text-[11px] font-black px-2 py-0.5 rounded-full ${lackMp ? 'bg-rose-500/20 text-rose-300' : 'bg-indigo-500/25 text-indigo-300'}">${mpBadgeText}</span>` : `<span class="text-[10px] font-bold text-slate-400">消費MP: 0</span>`}
                                    </div>
                                    <div class="text-xs text-slate-300 mt-0.5">${sk.desc}</div>
                                </button>
                            `;
                        }).join('')}
                    </div>
                ` : `
                    <p class="text-xs text-slate-300 mb-3">後衛にいるため直接攻撃はできません。前衛と交代しますか？</p>
                `}

                <div class="flex gap-2">
                    ${!isFront ? `
                        <button onclick="swapPartySlot(0, ${partyIndex}); closeSkillPopup();" class="flex-1 py-2.5 rounded-xl bg-miku text-slate-950 font-black text-xs cursor-pointer">
                            前衛1と交代
                        </button>
                        <button onclick="swapPartySlot(1, ${partyIndex}); closeSkillPopup();" class="flex-1 py-2.5 rounded-xl bg-teal-500 text-slate-950 font-black text-xs cursor-pointer">
                            前衛2と交代
                        </button>
                    ` : `
                        <button onclick="swapPartySlot(${partyIndex}, 2); closeSkillPopup();" class="flex-1 py-2.5 rounded-xl bg-slate-800 hover:bg-slate-700 text-slate-200 font-black text-xs border border-slate-600 cursor-pointer">
                            後衛1と交代
                        </button>
                        <button onclick="swapPartySlot(${partyIndex}, 3); closeSkillPopup();" class="flex-1 py-2.5 rounded-xl bg-slate-800 hover:bg-slate-700 text-slate-200 font-black text-xs border border-slate-600 cursor-pointer">
                            後衛2と交代
                        </button>
                    `}
                </div>
            `;

            document.getElementById('skill-popup-modal').classList.remove('hidden');
        }

        function closeSkillPopup() {
            document.getElementById('skill-popup-modal').classList.add('hidden');
        }

        function computeDamage(attackerUnit, basePower, targetEnemy, ignoreDef = 0) {
            let effAtk = Math.round((attackerUnit.atk + attackerUnit.bonusAtk) * (attackerUnit.tempAtkMult || 1));
            if (attackerUnit.passive && attackerUnit.passive.type === 'low_hp_atk') {
                if (attackerUnit.hp <= attackerUnit.maxHp * 0.5) {
                    effAtk += attackerUnit.passive.bonusAtk;
                }
            }
            let mult = 1;
            let isCrit = false;
            if (attackerUnit.passive && attackerUnit.passive.type === 'crit') {
                if (Math.random() * 100 < attackerUnit.passive.chance) {
                    mult = attackerUnit.passive.mult;
                    isCrit = true;
                }
            }
            const raw = (effAtk + basePower) * mult;
            const enemyDef = Math.max(0, targetEnemy.def - targetEnemy.defDown - ignoreDef);
            return { dmg: Math.max(1, Math.round(raw - enemyDef)), isCrit };
        }

        function executePlayerSkill(partyIndex, skillIndex) {
            if (!battleState || battleState.busy) return;
            const unit = battleState.party[partyIndex];
            if (!unit || unit.acted || unit.hp <= 0) return;

            const skill = unit.skills[skillIndex];
            if (!skill) return;

            const mpNeed = skillIndex === 1 ? (skill.consumeAllMp ? 1 : (skill.mpCost || 0)) : 0;
            if (unit.mp < mpNeed) {
                showToast(`MPが足りません（必要MP: ${mpNeed} / 現在MP: ${unit.mp}）`);
                return;
            }
            let spentMp = mpNeed;
            if (skillIndex === 1 && skill.consumeAllMp) {
                spentMp = unit.mp;
                unit.mp = 0;
            } else if (mpNeed > 0) {
                unit.mp = Math.max(0, unit.mp - mpNeed);
            }

            closeSkillPopup();
            unit.acted = true;

            const aliveEnemies = getAliveEnemies();
            const primaryEnemy = aliveEnemies[0];
            const passiveActive = (unit.skillSealedTurns || 0) <= 0;

            let hitCount = 1;
            if (skill.type === 'multi') {
                hitCount = skill.hits || 2;
            } else if (passiveActive && unit.passive && unit.passive.type === 'triple_hit' && Math.random() * 100 < unit.passive.chance) {
                hitCount = 3;
            } else if (passiveActive && unit.passive && unit.passive.type === 'double_hit' && Math.random() * 100 < unit.passive.chance) {
                hitCount = 2;
            }

            if (skill.type === 'buff_party_all_stats_pct') {
                const ratio = skill.ratio || 0.10;
                battleState.party.forEach(ally => {
                    if (ally && ally.hp > 0) {
                        const hpGain = Math.max(1, Math.round(ally.maxHp * ratio));
                        ally.maxHp += hpGain;
                        ally.hp += hpGain;
                        ally.atk = Math.round(ally.atk * (1 + ratio));
                        ally.def = Math.round(ally.def * (1 + ratio));
                        ally.spd = Math.min(60, Math.round(ally.spd * (1 + ratio) + 1));
                    }
                });
                playSfx('levelup');
                pushBattleLog(`🌌 ${unit.creator.name} の「${skill.name}」（MP-${spentMp}）！前衛・後衛の味方全員の全ステータスが10%アップ！`);
            } else if (skill.type === 'restore_ally_mp') {
                const gain = skill.mpGain || 3;
                const candidates = getAliveParty().filter(p => p.uid !== unit.uid && p.mp < p.maxMp);
                const targetAlly = candidates.sort((a, b) => (a.mp / a.maxMp) - (b.mp / b.maxMp))[0] || getAliveParty().find(p => p.uid !== unit.uid) || unit;
                const actualMp = Math.min(targetAlly.maxMp - targetAlly.mp, gain);
                targetAlly.mp += actualMp;
                playSfx('heal');
                pushBattleLog(`✨ ${unit.creator.name} の「${skill.name}」で ${targetAlly.creator.name} のMPを+${actualMp}回復！`);
            } else if (skill.type === 'heal_front_flat') {
                const rec = skill.heal || 30;
                battleState.party.slice(0, 2).forEach(f => {
                    if (f && f.hp > 0) f.hp = Math.min(f.maxHp, f.hp + rec);
                });
                playSfx('heal');
                pushBattleLog(`🥤 ${unit.creator.name} の「${skill.name}」（MP-${spentMp}）で前衛を${rec}回復！`);
            } else if (skill.type === 'decay_heal_pct') {
                const ratio = Math.max(0, (skill.startRatio || 0.20) - (unit.brainrotUses || 0) * (skill.stepDown || 0.05));
                unit.brainrotUses = (unit.brainrotUses || 0) + 1;
                const rec = Math.round(unit.maxHp * ratio);
                const actual = Math.min(unit.maxHp - unit.hp, rec);
                unit.hp += actual;
                playSfx('heal');
                pushBattleLog(`🧠 ${unit.creator.name} の「${skill.name}」でHPを${Math.round(ratio * 100)}%（+${actual}）回復！`);
            } else if (skill.type === 'buff_front_all_stats_pct') {
                const ratio = skill.ratio || 0.15;
                battleState.party.slice(0, 2).forEach(f => {
                    if (f && f.hp > 0) {
                        const hpGain = Math.max(1, Math.round(f.maxHp * ratio));
                        f.maxHp += hpGain;
                        f.hp += hpGain;
                        f.atk = Math.round(f.atk * (1 + ratio));
                        f.def = Math.round(f.def * (1 + ratio));
                        f.spd = Math.min(60, Math.round(f.spd * (1 + ratio) + 1));
                    }
                });
                playSfx('levelup');
                pushBattleLog(`🎪 ${unit.creator.name} の「${skill.name}」！前衛の味方全員の全ステータスが15%アップ！`);
            } else if (skill.type === 'fixed_brainwash' && primaryEnemy) {
                const dealt = skill.fixedDamage || 40;
                primaryEnemy.hp = Math.max(0, primaryEnemy.hp - dealt);
                primaryEnemy.brainwashTurns = Math.max(primaryEnemy.brainwashTurns || 0, skill.turns || 3);
                primaryEnemy.brainwashChance = skill.ffChance || 50;
                if (unit.fireEnchanted && primaryEnemy.hp > 0) primaryEnemy.burnTurns = Math.max(primaryEnemy.burnTurns, 4);
                playSfx('skill');
                setTimeout(() => playSfx('hit'), 80);
                pushBattleLog(`🌀 ${unit.creator.name} の「${skill.name}」（MP-${spentMp}）で${primaryEnemy.name}に${dealt}ダメージ＆3ターンの洗脳状態にした！`);
            } else if (skill.type === 'multi_fixed' && primaryEnemy) {
                const perHit = skill.damagePerHit || 44;
                const hits = skill.hits || 2;
                const totalDealt = perHit * hits;
                primaryEnemy.hp = Math.max(0, primaryEnemy.hp - totalDealt);
                if (unit.fireEnchanted && primaryEnemy.hp > 0) primaryEnemy.burnTurns = Math.max(primaryEnemy.burnTurns, 4);
                playSfx('skill');
                setTimeout(() => playSfx('hit'), 80);
                pushBattleLog(`🌊 ${unit.creator.name} の「${skill.name}」で${primaryEnemy.name}に${perHit}×${hits}ダメージ（合計${totalDealt}）！`);
            } else if (skill.type === 'aoe_multi_fixed') {
                const perHit = skill.damagePerHit || 10;
                const hits = skill.hits || 3;
                const eachTotal = perHit * hits;
                let totalDealt = 0;
                aliveEnemies.forEach(en => {
                    en.hp = Math.max(0, en.hp - eachTotal);
                    totalDealt += eachTotal;
                    if (unit.fireEnchanted && en.hp > 0) en.burnTurns = Math.max(en.burnTurns, 4);
                });
                playSfx('skill');
                setTimeout(() => playSfx('hit'), 90);
                pushBattleLog(`🔫 ${unit.creator.name} の「${skill.name}」で敵全体に${perHit}×${hits}ダメージ（合計${totalDealt}）！`);
            } else if (skill.type === 'all_bet_doom') {
                const ratio = skill.ratio || 0.80;
                const hpGain = Math.max(1, Math.round(unit.maxHp * ratio));
                unit.maxHp += hpGain;
                unit.hp += hpGain;
                unit.atk = Math.round(unit.atk * (1 + ratio));
                unit.def = Math.round(unit.def * (1 + ratio));
                unit.spd = Math.min(65, Math.round(unit.spd * (1 + ratio) + 2));
                unit.doomCountdown = skill.doomTurns || 5;
                playSfx('levelup');
                pushBattleLog(`💀 ${unit.creator.name} の「${skill.name}」（MP全消費:${spentMp}）！全ステータスが80%上昇！（5ターン後に必ず戦闘不能）`);
            } else if (skill.type === 'random_fixed' && primaryEnemy) {
                const minD = skill.minDamage || 10;
                const maxD = skill.maxDamage || 80;
                const dealt = Math.floor(Math.random() * (maxD - minD + 1)) + minD;
                primaryEnemy.hp = Math.max(0, primaryEnemy.hp - dealt);
                if (unit.fireEnchanted && primaryEnemy.hp > 0) {
                    primaryEnemy.burnTurns = Math.max(primaryEnemy.burnTurns, 4);
                }
                playSfx('skill');
                setTimeout(() => playSfx('hit'), 80);
                pushBattleLog(`🎲 ${unit.creator.name} の「${skill.name}」で${primaryEnemy.name}にランダム${dealt}ダメージ！`);
            } else if (skill.type === 'seal_skill' && primaryEnemy) {
                const turns = skill.sealTurns || 2;
                primaryEnemy.skillSealedTurns = Math.max(primaryEnemy.skillSealedTurns || 0, turns);
                playSfx('skill');
                pushBattleLog(`🚫 ${unit.creator.name} の「${skill.name}」（MP-${mpNeed}）で${primaryEnemy.name}のスキルを${turns}ターン無効化した！`);
            } else if (skill.type === 'fixed_paralyze' && primaryEnemy) {
                const dealt = skill.fixedDamage || 30;
                primaryEnemy.hp = Math.max(0, primaryEnemy.hp - dealt);
                primaryEnemy.paralyzeTurns = Math.max(primaryEnemy.paralyzeTurns || 0, skill.paralyzeTurns || 4);
                if (unit.fireEnchanted && primaryEnemy.hp > 0) {
                    primaryEnemy.burnTurns = Math.max(primaryEnemy.burnTurns, 4);
                }
                playSfx('skill');
                setTimeout(() => playSfx('hit'), 80);
                pushBattleLog(`⚡ ${unit.creator.name} の「${skill.name}」で${primaryEnemy.name}に${dealt}ダメージ＆麻痺状態（25%で攻撃不可）にした！`);
            } else if (skill.type === 'weaken_atk_pct' && primaryEnemy) {
                const pct = skill.pct || 0.10;
                const pctLabel = Math.round(pct * 100);
                const down = Math.max(1, Math.round(primaryEnemy.atk * pct));
                primaryEnemy.atk = Math.max(1, primaryEnemy.atk - down);
                playSfx('skill');
                pushBattleLog(`👢 ${unit.creator.name} の「${skill.name}」（MP-${spentMp}）で${primaryEnemy.name}の攻撃力が${pctLabel}%（-${down}）ダウン！`);
            } else if (skill.type === 'all_bet_boost') {
                const ratio = skill.ratio || 0.80;
                const hpGain = Math.max(1, Math.round(unit.maxHp * ratio));
                unit.maxHp += hpGain;
                unit.hp += hpGain;
                unit.atk = Math.round(unit.atk * (1 + ratio));
                unit.def = Math.round(unit.def * (1 + ratio));
                unit.spd = Math.min(60, Math.round(unit.spd * (1 + ratio) + 2));
                playSfx('levelup');
                pushBattleLog(`🎰 ${unit.creator.name} の「${skill.name}」（MP全消費:${spentMp}）！振り切り全BETで全ステータスが80%上昇！`);
            } else if (skill.type === 'fixed_stun' && primaryEnemy) {
                const dealt = skill.fixedDamage || 30;
                primaryEnemy.hp = Math.max(0, primaryEnemy.hp - dealt);
                primaryEnemy.stunTurns = Math.max(primaryEnemy.stunTurns || 0, skill.stunTurns || 2);
                if (unit.fireEnchanted && primaryEnemy.hp > 0) {
                    primaryEnemy.burnTurns = Math.max(primaryEnemy.burnTurns, 4);
                }
                playSfx('skill');
                setTimeout(() => playSfx('hit'), 80);
                pushBattleLog(`⛓️ ${unit.creator.name} の「${skill.name}」（MP-${mpNeed}）で${primaryEnemy.name}に${dealt}ダメージ＆${skill.stunTurns || 2}ターン行動不能！`);
            } else if (skill.type === 'enchant_fire') {
                unit.fireEnchanted = true;
                playSfx('skill');
                pushBattleLog(`🔥 ${unit.creator.name} が「${skill.name}」を発動！火属性付与(エンチャントファイア)状態になった！`);
            } else if (skill.type === 'recoil_attack' && primaryEnemy) {
                const dealt = skill.fixedDamage || 50;
                const recoil = skill.recoilDamage || 20;
                primaryEnemy.hp = Math.max(0, primaryEnemy.hp - dealt);
                unit.hp = Math.max(0, unit.hp - recoil);
                if (unit.fireEnchanted && primaryEnemy.hp > 0) {
                    primaryEnemy.burnTurns = Math.max(primaryEnemy.burnTurns, 4);
                }
                playSfx('skill');
                setTimeout(() => playSfx('hit'), 80);
                pushBattleLog(`💥 ${unit.creator.name} の「${skill.name}」でI see→爆死！${primaryEnemy.name}に${dealt}ダメージ、自身にも${recoil}ダメージ！`);
            } else if (skill.type === 'stun_gamble' && primaryEnemy) {
                primaryEnemy.stunTurns = Math.max(primaryEnemy.stunTurns, skill.stunTurns || 2);
                playSfx('skill');
                let logMsg = `🌀 ${unit.creator.name} の「${skill.name}」で${primaryEnemy.name}を${skill.stunTurns || 2}ターン行動不能にした！`;
                if (Math.random() * 100 < (skill.selfStunChance || 50)) {
                    unit.stunTurns = Math.max(unit.stunTurns, 1);
                    logMsg += ` しかし自身も金縛りに遭い動けなくなった！`;
                }
                pushBattleLog(logMsg);
            } else if (skill.type === 'fixed_def_down' && primaryEnemy) {
                const dealt = skill.fixedDamage || 35;
                const down = skill.defDown || 1;
                primaryEnemy.hp = Math.max(0, primaryEnemy.hp - dealt);
                primaryEnemy.defDown += down;
                if (unit.fireEnchanted && primaryEnemy.hp > 0) {
                    primaryEnemy.burnTurns = Math.max(primaryEnemy.burnTurns, 4);
                }
                playSfx('skill');
                setTimeout(() => playSfx('hit'), 80);
                pushBattleLog(`⚔️ ${unit.creator.name} の「${skill.name}」で${primaryEnemy.name}に${dealt}ダメージ＆防御力−${down}！`);
            } else if (skill.type === 'def_down_only' && primaryEnemy) {
                const down = skill.defDown || 3;
                primaryEnemy.defDown += down;
                playSfx('skill');
                pushBattleLog(`🙏 ${unit.creator.name} の「${skill.name}」で${primaryEnemy.name}の防御力を−${down}下げた！`);
            } else if (skill.type === 'debuff_immune') {
                const turns = skill.turns || 8;
                unit.debuffImmuneTurns = Math.max(unit.debuffImmuneTurns || 0, turns);
                unit.stunTurns = 0;
                unit.paralyzeTurns = 0;
                unit.skillSealedTurns = 0;
                playSfx('heal');
                pushBattleLog(`🛡️ ${unit.creator.name} の「${skill.name}」（MP-${spentMp}）でデバフを${turns}ターン無効化した！`);
            } else if (skill.type === 'single_dot_pct' && primaryEnemy) {
                const pct = skill.pct || 0.03;
                const pctLabel = Math.round(pct * 100);
                const turns = skill.turns || 4;
                const dotLabel = skill.label || skill.name;
                primaryEnemy.meltDotTurns = Math.max(primaryEnemy.meltDotTurns || 0, turns);
                primaryEnemy.meltDotPct = pct;
                primaryEnemy.meltDotLabel = dotLabel;
                playSfx('skill');
                pushBattleLog(`💧 ${unit.creator.name} の「${skill.name}」（MP-${spentMp}）！${primaryEnemy.name}を毎ターン${pctLabel}%ずつ削る！`);
            } else if (skill.type === 'rewind_front_hp') {
                battleState.party.slice(0, 2).forEach(f => {
                    if (f && f.hp > 0) {
                        f.hp = Math.min(f.maxHp, Math.max(1, f.prevTurnHp || f.hp));
                    }
                });
                playSfx('heal');
                pushBattleLog(`⏪ ${unit.creator.name} の「${skill.name}」（MP-${spentMp}）！前衛のHPが1ターン前の状態に戻った！`);
            } else if (skill.type === 'weaken_all_stats_pct' && primaryEnemy) {
                const pct = skill.pct || 0.10;
                const hpDown = Math.max(1, Math.round(primaryEnemy.maxHp * pct));
                primaryEnemy.maxHp = Math.max(1, primaryEnemy.maxHp - hpDown);
                primaryEnemy.hp = Math.min(primaryEnemy.maxHp, Math.max(1, primaryEnemy.hp - hpDown));
                primaryEnemy.atk = Math.max(1, Math.round(primaryEnemy.atk * (1 - pct)));
                primaryEnemy.def = Math.max(0, Math.round(primaryEnemy.def * (1 - pct)));
                primaryEnemy.spd = Math.max(0, Math.round(primaryEnemy.spd * (1 - pct)));
                playSfx('skill');
                pushBattleLog(`😛 ${unit.creator.name} の「${skill.name}」（MP-${spentMp}）！${primaryEnemy.name}の全ステータスが10%ダウンした！`);
            } else if (skill.type === 'fixed_attack' && primaryEnemy) {
                const dealt = skill.fixedDamage || 35;
                primaryEnemy.hp = Math.max(0, primaryEnemy.hp - dealt);
                playSfx('skill');
                setTimeout(() => playSfx('hit'), 80);
                let logMsg = `⚔️ ${unit.creator.name} の「${skill.name}」で${primaryEnemy.name}に${dealt}ダメージ！`;
                if (unit.fireEnchanted && primaryEnemy.hp > 0) {
                    primaryEnemy.burnTurns = Math.max(primaryEnemy.burnTurns, 4);
                    logMsg += ` さらに火傷状態を付与！`;
                }
                pushBattleLog(logMsg);
            } else if (skill.type === 'fixed_acc_down' && primaryEnemy) {
                const dealt = skill.fixedDamage || 80;
                const accDown = skill.accDown || 8;
                primaryEnemy.hp = Math.max(0, primaryEnemy.hp - dealt);
                primaryEnemy.accDown = (primaryEnemy.accDown || 0) + accDown;
                playSfx('skill');
                setTimeout(() => playSfx('hit'), 80);
                let logMsg = `🕶️ ${unit.creator.name} の「${skill.name}」（MP-${spentMp}）で${primaryEnemy.name}の命中率を${accDown}%下げ、${dealt}ダメージ！`;
                if (unit.fireEnchanted && primaryEnemy.hp > 0) {
                    primaryEnemy.burnTurns = Math.max(primaryEnemy.burnTurns, 4);
                    logMsg += ` さらに火傷状態を付与！`;
                }
                pushBattleLog(logMsg);
            } else if (skill.type === 'drunk_fixed_attack' && primaryEnemy) {
                const dealt = skill.fixedDamage || 30;
                const allies = getAliveParty().filter(p => p.uid !== unit.uid);
                if (allies.length > 0 && Math.random() * 100 < (skill.friendlyFireChance || 20)) {
                    const ally = allies[Math.floor(Math.random() * allies.length)];
                    ally.hp = Math.max(0, ally.hp - dealt);
                    playSfx('hit');
                    pushBattleLog(`🍶 ${unit.creator.name} の「${skill.name}」！泥酔して味方の${ally.creator.name}に${dealt}ダメージ！`);
                } else {
                    primaryEnemy.hp = Math.max(0, primaryEnemy.hp - dealt);
                    if (unit.fireEnchanted && primaryEnemy.hp > 0) primaryEnemy.burnTurns = Math.max(primaryEnemy.burnTurns, 4);
                    playSfx('skill');
                    setTimeout(() => playSfx('hit'), 80);
                    pushBattleLog(`🍶 ${unit.creator.name} の「${skill.name}」で${primaryEnemy.name}に${dealt}ダメージ！`);
                }
            } else if (skill.type === 'aoe_dot_pct') {
                const pct = skill.pct || 0.03;
                const turns = skill.turns || 4;
                aliveEnemies.forEach(en => {
                    en.decDotTurns = Math.max(en.decDotTurns || 0, turns);
                    en.decDotPct = pct;
                });
                playSfx('skill');
                pushBattleLog(`🌧️ ${unit.creator.name} の「${skill.name}」（MP-${mpNeed}）！雨が降り注ぎ毎ターン相手全体を3%削る！`);
            } else if (skill.type === 'buff_self_def') {
                const gain = skill.defGain || 3;
                unit.bonusDef += gain;
                playSfx('heal');
                pushBattleLog(`🛡️ ${unit.creator.name} が「${skill.name}」（MP-${mpNeed}）を発動！自身の防御力+${gain}！`);
            } else if (skill.type === 'buff_all_stats_pct') {
                const ratio = skill.ratio || 0.20;
                const pctLabel = Math.round(ratio * 100);
                const hpGain = Math.max(1, Math.round(unit.maxHp * ratio));
                unit.maxHp += hpGain;
                unit.hp += hpGain;
                unit.atk = Math.round(unit.atk * (1 + ratio));
                unit.def = Math.round(unit.def * (1 + ratio));
                unit.spd = Math.min(50, Math.round(unit.spd * (1 + ratio) + 1));
                playSfx('levelup');
                pushBattleLog(`⚡ ${unit.creator.name} が「${skill.name}」（MP-${mpNeed}）を発動！全ステータス+${pctLabel}%アップ！`);
            } else if (skill.type === 'aoe_fixed') {
                const dmgEach = skill.fixedDamage || 30;
                let totalDealt = 0;
                aliveEnemies.forEach(en => {
                    const mult = (unit.passive && unit.passive.type === 'crit' && Math.random() * 100 < unit.passive.chance) ? unit.passive.mult : 1;
                    const actual = Math.round(dmgEach * mult);
                    en.hp = Math.max(0, en.hp - actual);
                    totalDealt += actual;
                    if (unit.fireEnchanted && en.hp > 0) en.burnTurns = Math.max(en.burnTurns, 4);
                });
                playSfx('skill');
                setTimeout(() => playSfx('hit'), 90);
                pushBattleLog(`💣 ${unit.creator.name} の「${skill.name}」で敵全体に合計${totalDealt}ダメージ！`);
            } else if (skill.type === 'heal_pct') {
                const rec = Math.max(1, Math.round(unit.maxHp * (skill.healRatio || 0.10)));
                const actual = Math.min(unit.maxHp - unit.hp, rec);
                unit.hp += actual;
                playSfx('heal');
                pushBattleLog(`💤 ${unit.creator.name} が「${skill.name}」でHPを${Math.round((skill.healRatio || 0.10) * 100)}%（+${actual}）回復！`);
            } else if (skill.type === 'buff_front_def_pct') {
                const pct = skill.defPct || 0.03;
                battleState.party.slice(0, 2).forEach(front => {
                    if (front.hp > 0) {
                        const gain = Math.max(1, Math.round((front.def + front.bonusDef) * pct));
                        front.bonusDef += gain;
                    }
                });
                playSfx('heal');
                pushBattleLog(`◾️ ${unit.creator.name} が「${skill.name}」を発動！前衛の防御力が+3%アップ！`);
            } else if (skill.type === 'buff_spd') {
                unit.spd = Math.min(45, unit.spd + skill.value);
                playSfx('heal');
                pushBattleLog(`${unit.creator.name} が「${skill.name}」を発動！回避率+${skill.value}%`);
            } else if (skill.type === 'buff_atk') {
                unit.bonusAtk += skill.value;
                playSfx('skill');
                pushBattleLog(`${unit.creator.name} が「${skill.name}」を発動！攻撃力+${skill.value}`);
            } else if (skill.type === 'self_heal') {
                const healed = Math.min(unit.maxHp - unit.hp, skill.heal);
                unit.hp += healed;
                playSfx('heal');
                pushBattleLog(`${unit.creator.name} が「${skill.name}」でHPを${healed}回復！`);
            } else if (skill.type === 'heal_def') {
                battleState.party.slice(0, 2).forEach(front => {
                    if (front.hp > 0) {
                        const healed = Math.min(front.maxHp - front.hp, skill.heal);
                        front.hp += healed;
                        front.bonusDef += (skill.defGain || 0);
                    }
                });
                playSfx('heal');
                pushBattleLog(`${unit.creator.name} が「${skill.name}」を発動！前衛を回復＆防御強化`);
            } else if (skill.type === 'aoe') {
                let totalDealt = 0;
                aliveEnemies.forEach(en => {
                    const res = computeDamage(unit, skill.power, en, 0);
                    en.hp = Math.max(0, en.hp - res.dmg);
                    totalDealt += res.dmg;
                    if (unit.fireEnchanted && en.hp > 0) en.burnTurns = Math.max(en.burnTurns, 4);
                });
                playSfx('skill');
                setTimeout(() => playSfx('hit'), 90);
                pushBattleLog(`${unit.creator.name} の「${skill.name}」で敵全体に合計${totalDealt}ダメージ！`);
            } else if (primaryEnemy) {
                let totalDealt = 0;
                let anyCrit = false;
                const pierce = skill.type === 'pierce' ? (skill.pierce || 0) : 0;
                for (let h = 0; h < hitCount; h++) {
                    if (primaryEnemy.hp <= 0) break;
                    const res = computeDamage(unit, skill.power, primaryEnemy, pierce);
                    primaryEnemy.hp = Math.max(0, primaryEnemy.hp - res.dmg);
                    totalDealt += res.dmg;
                    if (res.isCrit) anyCrit = true;
                }
                if (unit.fireEnchanted && primaryEnemy.hp > 0) {
                    primaryEnemy.burnTurns = Math.max(primaryEnemy.burnTurns, 4);
                }
                if (skill.type === 'weaken_atk' && skill.defDown) {
                    primaryEnemy.defDown += skill.defDown;
                }
                if (skill.type === 'drain' && skill.drainRatio) {
                    const recovered = Math.min(unit.maxHp - unit.hp, Math.round(totalDealt * skill.drainRatio));
                    unit.hp += recovered;
                    playSfx('skill');
                    setTimeout(() => playSfx('heal'), 110);
                    pushBattleLog(`${unit.creator.name} の「${skill.name}」で${totalDealt}ダメージ＆HP${recovered}吸収！`);
                } else {
                    playSfx('skill');
                    setTimeout(() => playSfx('hit'), 80);
                    pushBattleLog(`${anyCrit ? '💥クリティカル！ ' : ''}${unit.creator.name} の「${skill.name}」で${primaryEnemy.name}に${totalDealt}ダメージ！`);
                }
            }

            const isOffensiveAction = ['fixed_attack', 'aoe_fixed', 'multi_fixed', 'aoe_multi_fixed', 'fixed_brainwash', 'random_fixed', 'fixed_paralyze', 'fixed_stun', 'recoil_attack', 'fixed_def_down', 'drunk_fixed_attack', 'aoe', 'attack', 'multi', 'drain', 'pierce', 'weaken_atk'].includes(skill.type);
            if (isOffensiveAction && passiveActive && unit.passive && unit.passive.type === 'sin_stack_atk_pct') {
                unit.sinStacks = (unit.sinStacks || 0) + 1;
                const gain = Math.max(1, Math.round(unit.atk * (unit.passive.pct || 0.05)));
                unit.bonusAtk += gain;
                pushBattleLog(`✝️【${unit.passive.name}】Errare humanum est…蓄積した罪（${unit.sinStacks}回）により${unit.creator.name}の攻撃力が5%（+${gain}）上がった！`);
            }

            if (passiveActive && unit.passive && unit.passive.type === 'reeducation_ff') {
                const allies = getAliveParty().filter(p => p.uid !== unit.uid);
                if (allies.length > 0 && Math.random() * 100 < (unit.passive.chance || 20)) {
                    const ally = allies[Math.floor(Math.random() * allies.length)];
                    const ffDmg = Math.max(1, Math.round((unit.atk + unit.bonusAtk) - (ally.def + ally.bonusDef)));
                    ally.hp = Math.max(0, ally.hp - ffDmg);
                    playSfx('hit');
                    pushBattleLog(`💢【${unit.passive.name}】道徳なんて死んでしまえ！${unit.creator.name}が味方の${ally.creator.name}に${ffDmg}ダメージ！`);
                }
            }

            checkReactivePassives();
            normalizeFrontlineIfNeeded();

            if (getAliveEnemies().length === 0) {
                handleStageVictory();
                return;
            }
            if (getAliveParty().length === 0) {
                handleStageDefeat();
                return;
            }

            const front = getFrontlineUnits();
            const allFrontActed = front.length > 0 && front.every(u => u.acted);
            if (allFrontActed) {
                executeEndOfTurnAndEnemyPhase();
            } else {
                renderBattleArena();
            }
        }

        function executeEndOfTurnAndEnemyPhase() {
            if (!battleState) return;
            battleState.busy = true;
            renderBattleArena();

            setTimeout(() => {
                battleState.party.forEach((u, idx) => {
                    if (u.hp <= 0) return;
                    if (idx >= 2) {
                        const rec = Math.max(1, Math.round(u.maxHp * 0.12));
                        const actual = Math.min(u.maxHp - u.hp, rec);
                        if (actual > 0) {
                            u.hp += actual;
                            pushBattleLog(`後衛の${u.creator.name}がHPを${actual}自動回復！`);
                        }
                    }
                    u.mp = Math.min(u.maxMp, u.mp + 3);
                });

                battleState.party.forEach((u, idx) => {
                    if (u.hp <= 0 || !u.passive || u.skillSealedTurns > 0) return;
                    if (u.passive.type === 'regen') {
                        const actual = Math.min(u.maxHp - u.hp, u.passive.heal);
                        if (actual > 0) {
                            u.hp += actual;
                            pushBattleLog(`【${u.passive.name}】${u.creator.name}がHP${actual}回復！`);
                        }
                    } else if (u.passive.type === 'regen_pct') {
                        const rec = Math.max(1, Math.round(u.maxHp * (u.passive.pct || 0.01)));
                        const actual = Math.min(u.maxHp - u.hp, rec);
                        if (actual > 0) {
                            u.hp += actual;
                            pushBattleLog(`【${u.passive.name}】${u.creator.name}のHPが1%（+${actual}）回復！`);
                        }
                    } else if (u.passive.type === 'front_regen_pct' && idx < 2) {
                        const pct = u.passive.pct || 0.05;
                        battleState.party.slice(0, 2).forEach(f => {
                            if (f && f.hp > 0) {
                                const rec = Math.max(1, Math.round(f.maxHp * pct));
                                const actual = Math.min(f.maxHp - f.hp, rec);
                                if (actual > 0) {
                                    f.hp += actual;
                                    pushBattleLog(`🐰【${u.passive.name}】前衛の${f.creator.name}のHPが5%（+${actual}）回復！`);
                                }
                            }
                        });
                    } else if (u.passive.type === 'front_party_heal_flat' && idx < 2) {
                        const healVal = u.passive.heal || 3;
                        battleState.party.forEach(ally => {
                            if (ally && ally.hp > 0) {
                                ally.hp = Math.min(ally.maxHp, ally.hp + healVal);
                            }
                        });
                        pushBattleLog(`💐【${u.passive.name}】味方全員のHPが${healVal}回復！`);
                    } else if (u.passive.type === 'turn_atk_pct') {
                        const gain = Math.max(1, Math.round(u.atk * (u.passive.pct || 0.05)));
                        u.bonusAtk += gain;
                        pushBattleLog(`☄️【${u.passive.name}】${u.creator.name}の攻撃力が5%（+${gain}）上昇！`);
                    } else if (u.passive.type === 'sleepwalker_trade') {
                        const hpLoss = Math.max(1, Math.round(u.maxHp * (u.passive.hpLossPct || 0.05)));
                        u.hp = Math.max(0, u.hp - hpLoss);
                        const atkGain = Math.max(1, Math.round(u.atk * (u.passive.atkGainPct || 0.05)));
                        u.bonusAtk += atkGain;
                        pushBattleLog(`🌙【${u.passive.name}】${u.creator.name}のHPが5%（-${hpLoss}）減少し、攻撃力が5%（+${atkGain}）上昇した！`);
                    } else if (u.passive.type === 'gluttony_regen_slow') {
                        const rec = Math.max(1, Math.round(u.maxHp * (u.passive.healPct || 0.10)));
                        const actual = Math.min(u.maxHp - u.hp, rec);
                        u.hp += actual;
                        u.spd = Math.max(0, u.spd - (u.passive.spdDown || 1));
                        pushBattleLog(`🍔【${u.passive.name}】${u.creator.name}が10%（+${actual}）回復し、スピードが−1%下がった！`);
                    } else if (u.passive.type === 'turn_all_stats_pct') {
                        const pct = u.passive.pct || 0.01;
                        const hpGain = Math.max(1, Math.round(u.maxHp * pct));
                        u.maxHp += hpGain;
                        u.hp += hpGain;
                        u.atk += Math.max(1, Math.round(u.atk * pct));
                        u.def += Math.max(1, Math.round(u.def * pct));
                        u.spd = Math.min(60, u.spd + 1);
                        pushBattleLog(`👑【${u.passive.name}】${u.creator.name}の全ステータスが1%上昇した！`);
                    } else if (u.passive.type === 'turn_end_atk') {
                        u.bonusAtk += (u.passive.atkGain || 1);
                        pushBattleLog(`【${u.passive.name}】${u.creator.name}の攻撃力が+${u.passive.atkGain || 1}上昇！（現在ATK ${u.atk + u.bonusAtk}）`);
                    } else if (u.passive.type === 'callboy_drunk') {
                        if (Math.random() * 100 < (u.passive.healChance || 20)) {
                            const rec = Math.min(u.maxHp - u.hp, u.passive.heal || 30);
                            u.hp += rec;
                            u.bonusAtk += (u.passive.atkGain || 1);
                            playSfx('heal');
                            pushBattleLog(`🍺【${u.passive.name}】${u.creator.name}が酒を飲んでHP+${rec}＆攻撃力+${u.passive.atkGain || 1}！`);
                        }
                        const allies = getAliveParty().filter(p => p.uid !== u.uid);
                        if (allies.length > 0 && Math.random() * 100 < (u.passive.ffChance || 30)) {
                            const ally = allies[Math.floor(Math.random() * allies.length)];
                            const ffDmg = u.passive.ffDamage || 20;
                            ally.hp = Math.max(0, ally.hp - ffDmg);
                            playSfx('hit');
                            pushBattleLog(`🍻【${u.passive.name}】${u.creator.name}が酔って暴力的になり味方の${ally.creator.name}に${ffDmg}ダメージ！`);
                        }
                    } else if (u.passive.type === 'front_mp_regen') {
                        const mpGain = u.passive.mpGain || 1;
                        battleState.party.slice(0, 2).forEach(f => {
                            if (f && f.hp > 0) {
                                f.mp = Math.min(f.maxMp, f.mp + mpGain);
                            }
                        });
                        pushBattleLog(`📡【${u.passive.name}】前衛のMPが+${mpGain}回復！`);
                    } else if (u.passive.type === 'front_enemy_hp_drain_pct' && idx < 2) {
                        const pct = u.passive.pct || 0.01;
                        battleState.enemies.forEach(en => {
                            if (en.hp > 0) {
                                const drain = Math.max(1, Math.round(en.maxHp * pct));
                                en.hp = Math.max(0, en.hp - drain);
                                pushBattleLog(`🩸【${u.passive.name}】${en.name}のHPを${Math.round(pct * 100)}%（${drain}）下げた！`);
                            }
                        });
                    }

                    if (u.doomerActive && u.hp > 0) {
                        const drain = Math.max(1, Math.round(u.maxHp * 0.05));
                        u.hp = Math.max(0, u.hp - drain);
                        pushBattleLog(`🌃【ドゥーマー】幻覚の代償で${u.creator.name}のHPが5%（${drain}）減少！`);
                    }

                    if (u.doomCountdown > 0 && u.hp > 0) {
                        u.doomCountdown -= 1;
                        if (u.doomCountdown <= 0) {
                            u.hp = 0;
                            u.endureUsed = true;
                            u.revivedUsed = true;
                            playSfx('hit');
                            pushBattleLog(`💀【ジャンキーナイトオーケストラ】5ターン経過し、${u.creator.name}は力尽きた…！`);
                        } else {
                            pushBattleLog(`⏳ ${u.creator.name} の死のカウントダウン（残り${u.doomCountdown}ターン）`);
                        }
                    }
                });

                battleState.enemies.forEach(en => {
                    if (en.hp > 0 && en.burnTurns > 0) {
                        const burnDmg = Math.max(1, Math.round(en.maxHp * 0.01));
                        en.hp = Math.max(0, en.hp - burnDmg);
                        en.burnTurns -= 1;
                        pushBattleLog(`🔥 火傷ダメージ！${en.name}のHPが1%（${burnDmg}）削られた！`);
                    }
                    if (en.hp > 0 && en.decDotTurns > 0) {
                        const decDmg = Math.max(1, Math.round(en.maxHp * (en.decDotPct || 0.03)));
                        en.hp = Math.max(0, en.hp - decDmg);
                        en.decDotTurns -= 1;
                        pushBattleLog(`🌧️ 雨がやまないディセンバー！${en.name}のHPが3%（${decDmg}）削られた！`);
                    }
                    if (en.hp > 0 && en.meltDotTurns > 0) {
                        const dotPct = en.meltDotPct || 0.03;
                        const meltDmg = Math.max(1, Math.round(en.maxHp * dotPct));
                        en.hp = Math.max(0, en.hp - meltDmg);
                        en.meltDotTurns -= 1;
                        pushBattleLog(`💧 ${en.meltDotLabel || 'メルト'}！${en.name}のHPが${Math.round(dotPct * 100)}%（${meltDmg}）削られた！`);
                    }
                });

                checkReactivePassives();
                if (getAliveEnemies().length === 0) {
                    handleStageVictory();
                    return;
                }

                battleState.party.forEach(u => {
                    if (!u || u.hp <= 0 || (u.skillSealedTurns || 0) > 0) return;
                    if (u.passive && u.passive.type === 'villain_hp_swap' && !u.pinchHealedUsed) {
                        if (u.hp <= u.maxHp * 0.5) {
                            const backAllies = battleState.party.slice(2, 4).filter(b => b && b.hp > 0);
                            if (backAllies.length > 0) {
                                u.pinchHealedUsed = true;
                                const targetAlly = backAllies[Math.floor(Math.random() * backAllies.length)];
                                const myOldHp = u.hp;
                                const allyOldHp = targetAlly.hp;
                                u.hp = Math.min(u.maxHp, Math.max(1, allyOldHp));
                                targetAlly.hp = Math.min(targetAlly.maxHp, Math.max(1, myOldHp));
                                playSfx('skill');
                                pushBattleLog(`🌹【${u.passive.name}】HP半減！${u.creator.name}（HP${myOldHp}）と後衛の${targetAlly.creator.name}（HP${allyOldHp}）のHPを入れ替えた！`);
                            }
                        }
                    }
                });

                battleState.enemies.forEach(en => {
                    if (en.hp <= 0) return;
                    if (en.stunTurns > 0) {
                        pushBattleLog(`🌀 ${en.name} は行動不能で動けない！（残り${en.stunTurns}ターン）`);
                        en.stunTurns -= 1;
                        return;
                    }
                    if (en.paralyzeTurns > 0) {
                        en.paralyzeTurns -= 1;
                        if (Math.random() < 0.25) {
                            pushBattleLog(`⚡ ${en.name} は麻痺して攻撃できない！`);
                            return;
                        }
                    }

                    if (en.brainwashTurns > 0) {
                        en.brainwashTurns -= 1;
                        if (Math.random() * 100 < (en.brainwashChance || 50)) {
                            const others = getAliveEnemies().filter(o => o.uid !== en.uid);
                            const allyTarget = others.length > 0 ? others[Math.floor(Math.random() * others.length)] : en;
                            const bwDmg = Math.max(1, Math.round(en.atk - Math.max(0, allyTarget.def - allyTarget.defDown)));
                            allyTarget.hp = Math.max(0, allyTarget.hp - bwDmg);
                            playSfx('hit');
                            pushBattleLog(`🌀【メズマライザー洗脳】${en.name} は洗脳されて味方の ${allyTarget.name} に${bwDmg}ダメージを与えた！`);
                            return;
                        }
                    }

                    normalizeFrontlineIfNeeded();
                    const front = getFrontlineUnits();
                    if (front.length === 0) return;

                    const isAoeAttack = front.length >= 2 && Math.random() < 0.35;
                    const targets = isAoeAttack ? [...front] : [front[Math.floor(Math.random() * front.length)]];
                    if (isAoeAttack) {
                        pushBattleLog(`💥 ${en.name} の範囲攻撃！前衛全体に衝撃波が襲いかかる！`);
                    }

                    targets.forEach(target => {
                        if (!target || target.hp <= 0) return;
                        const targetPassiveActive = (target.skillSealedTurns || 0) <= 0;
                        const effectiveEvade = Math.min(90, target.spd + (en.accDown || 0));
                        if (targetPassiveActive && target.passive && target.passive.type === 'dissociate_nullify' && Math.random() * 100 < (target.passive.chance || 10)) {
                            playSfx('dodge');
                            pushBattleLog(`🐙【${target.passive.name}】${target.creator.name}が乖離して ${en.name} の攻撃を無効化した！`);
                        } else if (targetPassiveActive && target.passive && target.passive.type === 'clone_evade' && Math.random() * 100 < (target.passive.chance || 30)) {
                            playSfx('dodge');
                            pushBattleLog(`🚃【${target.passive.name}】${target.creator.name}は分身しているため ${en.name} の攻撃が当たらなかった！（30%回避）`);
                        } else if (Math.random() * 100 < effectiveEvade) {
                            playSfx('dodge');
                            pushBattleLog(`${target.creator.name} は ${en.name} の攻撃を回避した！（回避率 ${effectiveEvade}%）`);
                        } else {
                            const rawAtk = isAoeAttack ? Math.round(en.atk * 0.78) : en.atk;
                            const dmg = Math.max(1, Math.round(rawAtk - (target.def + target.bonusDef)));
                            target.hp = Math.max(0, target.hp - dmg);
                            playSfx('hit');
                            pushBattleLog(`${en.name} の${isAoeAttack ? '範囲攻撃' : '攻撃'}！${target.creator.name} に${dmg}ダメージ`);
                            if (targetPassiveActive && target.passive && target.passive.type === 'counter_double' && Math.random() * 100 < (target.passive.chance || 20)) {
                                const counterDmg = dmg * 2;
                                en.hp = Math.max(0, en.hp - counterDmg);
                                playSfx('skill');
                                pushBattleLog(`⚡【${target.passive.name}】私の右手に触れないで！${target.creator.name}が${en.name}に倍の${counterDmg}ダメージを返した！`);
                            }
                        }
                    });

                    let resolvedAny = true;
                    while (resolvedAny) {
                        resolvedAny = false;
                        front.forEach(t => {
                            if (t && t.hp <= 0) {
                                if (applyEndureOrReviveUnit(t, pushBattleLog, battleState.party, battleState.enemies)) {
                                    resolvedAny = true;
                                }
                            }
                        });
                    }
                    front.forEach(t => {
                        if (t && t.hp <= 0) {
                            pushBattleLog(`${t.creator.name} は戦闘不能になった…`);
                        }
                    });

                    battleState.party.forEach(mimicUnit => {
                        if (mimicUnit && mimicUnit.hp > 0 && (mimicUnit.skillSealedTurns || 0) <= 0 && mimicUnit.passive && mimicUnit.passive.type === 'chameleon_mimic') {
                            if (en.hp > 0 && Math.random() * 100 < (mimicUnit.passive.chance || 30)) {
                                const mimicDmg = Math.max(1, Math.round(en.atk - Math.max(0, en.def - en.defDown)));
                                en.hp = Math.max(0, en.hp - mimicDmg);
                                playSfx('skill');
                                pushBattleLog(`🦎【${mimicUnit.passive.name}】${mimicUnit.creator.name}が ${en.name} の攻撃を真似して${mimicDmg}ダメージを与えた！`);
                            }
                        }
                    });
                });

                checkReactivePassives();
                normalizeFrontlineIfNeeded();

                if (getAliveEnemies().length === 0) {
                    handleStageVictory();
                    return;
                }
                if (getAliveParty().length === 0) {
                    handleStageDefeat();
                    return;
                }

                battleState.turn += 1;
                applyTurnStartPassives();
                battleState.busy = false;
                renderBattleArena();
            }, 550);
        }

        function applyJackpotCoinBonus(baseReward) {
            const hasIyowaAlive = battleState && battleState.party.some(
                u => u && u.hp > 0 && u.passive && u.passive.type === 'jackpot_coin' && (u.skillSealedTurns || 0) <= 0
            );
            if (hasIyowaAlive && Math.floor(Math.random() * 7) === 0) {
                return { total: baseReward * 5, triggered: true };
            }
            return { total: baseReward, triggered: false };
        }

        function handleStageVictory() {
            const st = battleState.stageDef;
            const isFirst = !clearedStages.has(st.stage);
            const baseReward = isFirst ? st.firstReward : st.repeatReward;
            const jp = applyJackpotCoinBonus(baseReward);
            const reward = jp.total;
            clearedStages.add(st.stage);
            coins += reward;
            saveCollection();
            battleState.busy = true;
            playSfx('victory');
            if (jp.triggered) {
                pushBattleLog(`🎰【ジャックポット発動！】獲得コインが5倍になり、${reward}コインを獲得しました！`);
                showToast(`🎰 ジャックポット発動！コイン5倍で+${reward}コイン獲得！`);
            } else {
                pushBattleLog(`🎉 勝利！${reward}コインを獲得しました！`);
                showToast(`Stage ${st.stage} クリア！+${reward}コイン獲得！`);
            }
            renderBattleArena();
            setTimeout(() => {
                exitBattleToStages();
            }, 1300);
        }

        function handleStageDefeat() {
            const st = battleState.stageDef;
            const reward = st.consolationReward;
            coins += reward;
            saveCollection();
            battleState.busy = true;
            playSfx('defeat');
            pushBattleLog(`全滅… 参加賞として${reward}コインを獲得しました。`);
            renderBattleArena();
            showToast(`敗北… 参加賞+${reward}コイン獲得`);
            setTimeout(() => {
                exitBattleToStages();
            }, 1300);
        }

        function renderBattleArena() {
            if (!battleState) return;
            document.getElementById('battle-stage-label').textContent = `Stage ${battleState.stageDef.stage}`;
            document.getElementById('battle-turn-label').textContent = `TURN ${battleState.turn}`;
            document.getElementById('battle-phase-badge').textContent = battleState.busy ? '敵ターン / 処理中...' : 'あなたのターン';

            const enemyBox = document.getElementById('enemy-units-container');
            enemyBox.innerHTML = battleState.enemies.map(e => {
                const pct = Math.max(0, Math.round((e.hp / e.maxHp) * 100));
                const dead = e.hp <= 0;
                const statusTags = [
                    e.burnTurns > 0 ? `<span class="text-[9px] px-1.5 py-0.5 rounded bg-orange-500/20 text-orange-300 font-black">🔥火傷(${e.burnTurns})</span>` : '',
                    e.paralyzeTurns > 0 ? `<span class="text-[9px] px-1.5 py-0.5 rounded bg-yellow-500/20 text-yellow-300 font-black">⚡麻痺(${e.paralyzeTurns})</span>` : '',
                    e.decDotTurns > 0 ? `<span class="text-[9px] px-1.5 py-0.5 rounded bg-sky-500/20 text-sky-300 font-black">🌧️雨削り(${e.decDotTurns})</span>` : '',
                    e.meltDotTurns > 0 ? `<span class="text-[9px] px-1.5 py-0.5 rounded bg-cyan-500/20 text-cyan-300 font-black">💧${e.meltDotLabel || 'メルト'}(${e.meltDotTurns})</span>` : '',
                    e.brainwashTurns > 0 ? `<span class="text-[9px] px-1.5 py-0.5 rounded bg-fuchsia-500/20 text-fuchsia-300 font-black">🌀洗脳(${e.brainwashTurns})</span>` : '',
                    e.stunTurns > 0 ? `<span class="text-[9px] px-1.5 py-0.5 rounded bg-purple-500/20 text-purple-300 font-black">🌀行動不能(${e.stunTurns})</span>` : '',
                    e.skillSealedTurns > 0 ? `<span class="text-[9px] px-1.5 py-0.5 rounded bg-rose-500/20 text-rose-300 font-black">🚫スキル無効(${e.skillSealedTurns})</span>` : '',
                    (e.accDown || 0) > 0 ? `<span class="text-[9px] px-1.5 py-0.5 rounded bg-indigo-500/20 text-indigo-300 font-black">🕶️命中-${e.accDown}%</span>` : ''
                ].filter(Boolean).join('');

                return `
                    <div class="bg-slate-950/80 border ${dead ? 'border-slate-800 opacity-40' : 'border-rose-500/40'} rounded-2xl px-4 py-2.5 min-w-[160px] flex-1 max-w-[240px]">
                        <div class="flex items-center justify-between text-xs font-black mb-1">
                            <span class="text-white truncate">${e.name}</span>
                            <span class="text-rose-300 ml-2 shrink-0">${e.hp}/${e.maxHp}</span>
                        </div>
                        ${statusTags ? `<div class="flex flex-wrap gap-1 mb-1">${statusTags}</div>` : ''}
                        <div class="w-full h-2.5 bg-slate-900 rounded-full overflow-hidden">
                            <div class="h-full bg-gradient-to-r from-rose-500 to-amber-400 transition-all duration-300" style="width:${pct}%"></div>
                        </div>
                        <div class="text-[10px] text-slate-400 mt-1 flex justify-between">
                            <span>ATK ${e.atk}</span>
                            <span>DEF ${Math.max(0, e.def - e.defDown)}</span>
                            <span>SPD ${e.spd}%</span>
                        </div>
                    </div>
                `;
            }).join('');

            const logBox = document.getElementById('battle-log-box');
            logBox.innerHTML = battleState.logs.map(l => `<p class="leading-snug border-b border-slate-900 pb-0.5">${l}</p>`).join('');

            const renderMemberCard = (u, idx) => {
                if (!u) return `<div class="bg-slate-950/40 border border-dashed border-slate-800 rounded-2xl p-3 text-center text-xs text-slate-600">空き枠</div>`;
                const pct = Math.max(0, Math.round((u.hp / u.maxHp) * 100));
                const mpPct = Math.max(0, Math.round((u.mp / u.maxMp) * 100));
                const dead = u.hp <= 0;
                const badges = [
                    u.fireEnchanted ? '🔥火付与' : '',
                    u.doomerActive ? '🌃幻覚2倍' : '',
                    u.sinStacks > 0 ? `✝️罪×${u.sinStacks}` : '',
                    u.doomCountdown > 0 ? `💀あと${u.doomCountdown}T` : '',
                    u.paralyzeTurns > 0 ? '⚡麻痺' : '',
                    u.stunTurns > 0 ? '🌀金縛り' : '',
                    u.skillSealedTurns > 0 ? '🚫スキル無効' : '',
                    u.debuffImmuneTurns > 0 ? `🛡️デバフ無効(${u.debuffImmuneTurns})` : '',
                    (u.tempAtkMult || 1) > 1 ? '🔥ATK1.5倍' : ''
                ].filter(Boolean).join(' ');

                return `
                    <div onclick="${dead ? '' : `openSkillPopup(${idx})`}" class="bg-slate-950/80 border ${dead ? 'border-slate-800 opacity-40' : (u.acted ? 'border-slate-700' : 'border-miku/50 hover:border-miku cursor-pointer')} rounded-2xl p-2.5 flex items-center gap-3 transition">
                        ${generateCreatorIllustration(u.creator, "w-12 h-12")}
                        <div class="min-w-0 flex-grow">
                            <div class="flex items-center justify-between gap-1">
                                <span class="text-xs sm:text-sm font-black text-white truncate">${u.creator.name} ${badges ? `<span class="text-[10px] text-amber-300">${badges}</span>` : ''}</span>
                                <span class="text-[10px] font-black px-2 py-0.5 rounded-full ${dead ? 'bg-slate-800 text-slate-500' : (u.acted ? 'bg-slate-800 text-slate-400' : 'bg-miku/20 text-miku')}">
                                    ${dead ? '不能' : (u.acted ? '済' : '技選択')}
                                </span>
                            </div>
                            <div class="flex items-center justify-between text-[11px] font-bold mt-1">
                                <span class="text-emerald-300">HP ${u.hp}/${u.maxHp}</span>
                                <span class="text-indigo-300">MP ${u.mp}/${u.maxMp}</span>
                                <span class="text-slate-400">Lv.${u.level}</span>
                            </div>
                            <div class="w-full h-1.5 bg-slate-900 rounded-full overflow-hidden mt-1">
                                <div class="h-full bg-gradient-to-r from-emerald-400 to-miku transition-all duration-300" style="width:${pct}%"></div>
                            </div>
                            <div class="w-full h-1 bg-slate-900 rounded-full overflow-hidden mt-1">
                                <div class="h-full bg-gradient-to-r from-indigo-400 to-sky-400 transition-all duration-300" style="width:${mpPct}%"></div>
                            </div>
                        </div>
                    </div>
                `;
            };

            document.getElementById('battle-front-grid').innerHTML =
                renderMemberCard(battleState.party[0], 0) + renderMemberCard(battleState.party[1], 1);
            document.getElementById('battle-back-grid').innerHTML =
                renderMemberCard(battleState.party[2], 2) + renderMemberCard(battleState.party[3], 3);
        }

        function resetToTop() {
            if (isAnimating) return;
            switchMode('gacha');
            document.getElementById('result-view').classList.add('hidden');
            document.getElementById('top-view').classList.remove('hidden');
            updateEconomyUI();
        }

        /**
         * 6. 合言葉（暗号）オンライン対戦モード
         */
        function normalizePasscode(raw) {
            return String(raw || '').trim().toUpperCase();
        }

        function buildFighterFromCreatorId(creatorId, level, idx, ownerPrefix) {
            const creator = CREATORS_MASTER.find(c => c.id === creatorId) || CREATORS_MASTER[0];
            const spec = getBattleSpec(creator, level || 1);
            return {
                uid: `${ownerPrefix}_${creator.id}_${idx}`,
                creatorId: creator.id,
                creator,
                level: spec.level,
                hp: spec.maxHp,
                maxHp: spec.maxHp,
                prevTurnHp: spec.maxHp,
                mp: spec.maxMp,
                maxMp: spec.maxMp,
                atk: spec.atk,
                bonusAtk: 0,
                def: spec.def,
                bonusDef: 0,
                spd: spec.spd,
                passive: spec.passive,
                skills: spec.skills,
                acted: false,
                stunTurns: 0,
                paralyzeTurns: 0,
                skillSealedTurns: 0,
                debuffImmuneTurns: 0,
                tempAtkMult: 1,
                tempAtkMultTurns: 0,
                fireEnchanted: false,
                accDown: 0,
                burnTurns: 0,
                decDotTurns: 0,
                decDotPct: 0.03,
                meltDotTurns: 0,
                meltDotPct: 0.03,
                meltDotLabel: "メルト",
                brainwashTurns: 0,
                brainwashChance: 50,
                allStatsBoosted: false,
                doomerActive: false,
                brainrotUses: 0,
                sinStacks: 0,
                doomCountdown: 0,
                pinchHealedUsed: false,
                revivedUsed: false,
                endureUsed: false
            };
        }

        function buildMyOnlineParty() {
            ensureDeckValid();
            const sourceIds = deckIds.length > 0
                ? deckIds
                : CREATORS_MASTER.slice(0, 4).map(c => c.id);
            return sourceIds.slice(0, 4).map((id, idx) => buildFighterFromCreatorId(id, cardLevels[id] || 1, idx, 'me'));
        }

        function buildDemoOpponentParty() {
            const sampleIds = ['p_054', 'p_055', 'p_056', 'p_057'];
            return sampleIds.map((id, idx) => buildFighterFromCreatorId(id, 3, idx, 'opp'));
        }

        function getRoomStorageKey(passcode) {
            return `${ONLINE_CHANNEL_PREFIX}state_${encodeURIComponent(passcode)}`;
        }

        function broadcastOnlineMessage(payload) {
            if (!onlineState || !onlineState.passcode) return;
            const envelope = {
                ...payload,
                passcode: onlineState.passcode,
                senderId: onlineState.myClientId,
                ts: Date.now()
            };
            try {
                if (onlineChannel) onlineChannel.postMessage(envelope);
            } catch (e) {}
            try {
                localStorage.setItem(getRoomStorageKey(onlineState.passcode), JSON.stringify(envelope));
            } catch (e) {}
        }

        function attachRoomListeners(passcode) {
            detachRoomListeners();
            if ('BroadcastChannel' in window) {
                try {
                    onlineChannel = new BroadcastChannel(`${ONLINE_CHANNEL_PREFIX}${passcode}`);
                    onlineChannel.onmessage = (ev) => handleIncomingOnlineMessage(ev.data);
                } catch (e) {
                    onlineChannel = null;
                }
            }
            onlinePollTimer = setInterval(() => {
                if (!onlineState || onlineState.passcode !== passcode) return;
                try {
                    const raw = localStorage.getItem(getRoomStorageKey(passcode));
                    if (!raw) return;
                    const data = JSON.parse(raw);
                    if (data && data.ts && data.ts > (onlineState.lastSeenTs || 0) && data.senderId !== onlineState.myClientId) {
                        onlineState.lastSeenTs = data.ts;
                        handleIncomingOnlineMessage(data);
                    }
                } catch (e) {}
            }, 350);
        }

        function detachRoomListeners() {
            if (onlineChannel) {
                try { onlineChannel.close(); } catch (e) {}
                onlineChannel = null;
            }
            if (onlinePollTimer) {
                clearInterval(onlinePollTimer);
                onlinePollTimer = null;
            }
        }

        function createPasswordRoom() {
            if (deckIds.length === 0 && collectedIds.size === 0) {
                showToast('まずはガチャでボカロPを獲得してください！');
                switchMode('gacha');
                return;
            }
            const code = normalizePasscode(document.getElementById('passcode-input').value);
            if (!code) {
                showToast('合言葉（暗号）を入力してください');
                return;
            }
            playSfx('click');
            const myParty = buildMyOnlineParty();
            onlineState = {
                passcode: code,
                myClientId: `client_${Math.random().toString(36).slice(2, 9)}`,
                isHost: true,
                status: 'waiting',
                opponentName: '対戦相手',
                turn: 1,
                isMyTurn: true,
                myParty,
                enemyParty: [],
                logs: [`合言葉「${code}」の部屋を作成しました。相手の参加を待っています…`],
                lastSeenTs: Date.now()
            };
            attachRoomListeners(code);
            broadcastOnlineMessage({
                type: 'room_created',
                hostPartySnapshot: myParty.map(u => ({ creatorId: u.creatorId, level: u.level }))
            });
            renderOnlineLobby();
            showToast(`合言葉「${code}」で部屋を作成しました`);
        }

        function joinPasswordRoom() {
            if (deckIds.length === 0 && collectedIds.size === 0) {
                showToast('まずはガチャでボカロPを獲得してください！');
                switchMode('gacha');
                return;
            }
            const code = normalizePasscode(document.getElementById('passcode-input').value);
            if (!code) {
                showToast('参加する合言葉（暗号）を入力してください');
                return;
            }
            playSfx('gacha_start');
            const myParty = buildMyOnlineParty();
            onlineState = {
                passcode: code,
                myClientId: `client_${Math.random().toString(36).slice(2, 9)}`,
                isHost: false,
                status: 'active',
                opponentName: 'ホストプレイヤー',
                turn: 1,
                isMyTurn: false,
                myParty,
                enemyParty: buildDemoOpponentParty(),
                logs: [`合言葉「${code}」の部屋に参加しました！バトル開始！`],
                lastSeenTs: Date.now()
            };
            attachRoomListeners(code);
            broadcastOnlineMessage({
                type: 'player_joined',
                challengerPartySnapshot: myParty.map(u => ({ creatorId: u.creatorId, level: u.level }))
            });
            renderOnlineLobby();
            showToast(`合言葉「${code}」で対戦を開始しました！`);
        }

        function simulateRemoteChallengerJoin() {
            if (!onlineState || onlineState.status !== 'waiting') return;
            playSfx('gacha_start');
            onlineState.status = 'active';
            onlineState.opponentName = 'リモート対戦相手';
            onlineState.isMyTurn = true;
            onlineState.enemyParty = buildDemoOpponentParty();
            pushOnlineLog(`${onlineState.opponentName} が入室しました！バトル開始！`);
            renderOnlineLobby();
        }

        function leaveOnlineRoom() {
            if (onlineState) {
                broadcastOnlineMessage({ type: 'player_left' });
            }
            detachRoomListeners();
            onlineState = null;
            closeSkillPopup();
            renderOnlineLobby();
            showToast('合言葉ルームから退出しました');
        }

        function handleIncomingOnlineMessage(msg) {
            if (!msg || !onlineState || msg.passcode !== onlineState.passcode) return;
            if (msg.senderId === onlineState.myClientId) return;

            if (msg.type === 'player_joined' && onlineState.isHost) {
                const snap = Array.isArray(msg.challengerPartySnapshot) ? msg.challengerPartySnapshot : [];
                onlineState.enemyParty = snap.length > 0
                    ? snap.map((s, i) => buildFighterFromCreatorId(s.creatorId, s.level, i, 'opp'))
                    : buildDemoOpponentParty();
                onlineState.status = 'active';
                onlineState.opponentName = '遠くの対戦相手';
                onlineState.isMyTurn = true;
                pushOnlineLog(`${onlineState.opponentName} が合言葉で参加しました！対戦スタート！`);
                playSfx('gacha_reveal');
                broadcastOnlineMessage({
                    type: 'match_start_sync',
                    hostPartySnapshot: onlineState.myParty.map(u => ({ creatorId: u.creatorId, level: u.level }))
                });
                renderOnlineLobby();
            } else if (msg.type === 'match_start_sync' && !onlineState.isHost) {
                const snap = Array.isArray(msg.hostPartySnapshot) ? msg.hostPartySnapshot : [];
                if (snap.length > 0) {
                    onlineState.enemyParty = snap.map((s, i) => buildFighterFromCreatorId(s.creatorId, s.level, i, 'host'));
                }
                onlineState.status = 'active';
                renderOnlineLobby();
            } else if (msg.type === 'remote_turn_action') {
                applyRemoteOpponentAction(msg.action);
            } else if (msg.type === 'player_left') {
                pushOnlineLog('対戦相手が退出しました。');
                renderOnlineLobby();
            }
        }

        function pushOnlineLog(text) {
            if (!onlineState) return;
            onlineState.logs.unshift(text);
            if (onlineState.logs.length > 35) onlineState.logs.pop();
        }

        function renderOnlineLobby() {
            const lobbyView = document.getElementById('online-lobby-view');
            const arenaView = document.getElementById('online-arena-view');
            const waitingCard = document.getElementById('online-waiting-card');
            const pill = document.getElementById('online-status-pill');

            if (!onlineState || onlineState.status === 'idle') {
                lobbyView.classList.remove('hidden');
                arenaView.classList.add('hidden');
                waitingCard.classList.add('hidden');
                pill.textContent = '待機中';
                return;
            }

            if (onlineState.status === 'waiting') {
                lobbyView.classList.remove('hidden');
                arenaView.classList.add('hidden');
                waitingCard.classList.remove('hidden');
                document.getElementById('waiting-passcode-text').textContent = onlineState.passcode;
                pill.textContent = `部屋待機中: ${onlineState.passcode}`;
                return;
            }

            lobbyView.classList.add('hidden');
            waitingCard.classList.add('hidden');
            arenaView.classList.remove('hidden');
            pill.textContent = `対戦中: ${onlineState.passcode}`;
            renderOnlineArena();
        }

        function openOnlineSkillPopup(partyIndex) {
            if (!onlineState || onlineState.status !== 'active' || !onlineState.isMyTurn) {
                showToast('相手のターンまたは処理中です');
                return;
            }
            const unit = onlineState.myParty[partyIndex];
            if (!unit || unit.hp <= 0) return;

            const isFront = partyIndex < 2;
            const content = document.getElementById('skill-popup-content');

            content.innerHTML = `
                <div class="flex items-center justify-between mb-3">
                    <div class="flex items-center gap-3">
                        ${generateCreatorIllustration(unit.creator, "w-12 h-12")}
                        <div>
                            <h4 class="font-black text-white text-base">${unit.creator.name}（Lv.${unit.level}）</h4>
                            <p class="text-[11px] text-slate-400">HP ${unit.hp}/${unit.maxHp} | <span class="text-indigo-300 font-bold">MP ${unit.mp}/${unit.maxMp}</span> | ATK ${Math.round((unit.atk + unit.bonusAtk) * (unit.tempAtkMult || 1))} | DEF ${unit.def + unit.bonusDef}</p>
                        </div>
                    </div>
                    <button onclick="closeSkillPopup()" class="w-8 h-8 rounded-full bg-slate-800 hover:bg-slate-700 text-slate-400 hover:text-white cursor-pointer">
                        <i class="fa-solid fa-xmark"></i>
                    </button>
                </div>

                <div class="bg-slate-800/70 rounded-2xl p-2.5 mb-3 text-xs text-amber-300">
                    <span class="font-black">固有スキル：</span>${unit.passive.name}（${unit.passive.desc}）
                    ${unit.skillSealedTurns > 0 ? `<div class="text-rose-400 font-black mt-1">🚫 スキル無効化中（残り${unit.skillSealedTurns}ターン）</div>` : ''}
                </div>

                ${isFront ? `
                    <p class="text-xs font-black text-miku mb-2">技を選択して攻撃（${unit.acted ? '※行動済み' : '行動可能'}）</p>
                    <div class="space-y-2 mb-3">
                        ${unit.skills.map((sk, sIdx) => {
                            const mpNeed = sIdx === 1 ? (sk.consumeAllMp ? 1 : (sk.mpCost || 0)) : 0;
                            const lackMp = unit.mp < mpNeed;
                            const disabled = unit.acted || lackMp;
                            const mpBadgeText = sk.consumeAllMp ? `MP全消費 (現在${unit.mp})` : `必要MP: ${mpNeed}`;
                            return `
                                <button ${disabled ? 'disabled' : `onclick="executeOnlinePlayerSkill(${partyIndex}, ${sIdx})"`} class="w-full text-left p-3 rounded-2xl border transition ${disabled ? 'bg-slate-900 border-slate-800 opacity-50 cursor-not-allowed' : 'bg-slate-800 hover:bg-slate-700 border-miku/40 cursor-pointer'}">
                                    <div class="flex items-center justify-between gap-2">
                                        <span class="font-black text-sm text-white">${sk.name}</span>
                                        ${sIdx === 1 ? `<span class="text-[11px] font-black px-2 py-0.5 rounded-full ${lackMp ? 'bg-rose-500/20 text-rose-300' : 'bg-indigo-500/25 text-indigo-300'}">${mpBadgeText}</span>` : `<span class="text-[10px] font-bold text-slate-400">消費MP: 0</span>`}
                                    </div>
                                    <div class="text-xs text-slate-300 mt-0.5">${sk.desc}</div>
                                </button>
                            `;
                        }).join('')}
                    </div>
                ` : `
                    <p class="text-xs text-slate-300 mb-3">後衛にいるため直接攻撃はできません。前衛と交代しますか？</p>
                `}

                <div class="flex gap-2">
                    ${!isFront ? `
                        <button onclick="swapOnlinePartySlot(0, ${partyIndex}); closeSkillPopup();" class="flex-1 py-2.5 rounded-xl bg-miku text-slate-950 font-black text-xs cursor-pointer">前衛1と交代</button>
                        <button onclick="swapOnlinePartySlot(1, ${partyIndex}); closeSkillPopup();" class="flex-1 py-2.5 rounded-xl bg-teal-500 text-slate-950 font-black text-xs cursor-pointer">前衛2と交代</button>
                    ` : `
                        <button onclick="swapOnlinePartySlot(${partyIndex}, 2); closeSkillPopup();" class="flex-1 py-2.5 rounded-xl bg-slate-800 hover:bg-slate-700 text-slate-200 font-black text-xs border border-slate-600 cursor-pointer">後衛1と交代</button>
                        <button onclick="swapOnlinePartySlot(${partyIndex}, 3); closeSkillPopup();" class="flex-1 py-2.5 rounded-xl bg-slate-800 hover:bg-slate-700 text-slate-200 font-black text-xs border border-slate-600 cursor-pointer">後衛2と交代</button>
                    `}
                </div>
            `;

            document.getElementById('skill-popup-modal').classList.remove('hidden');
        }

        function swapOnlinePartySlot(idxA, idxB) {
            if (!onlineState || !onlineState.isMyTurn) return;
            if (!onlineState.myParty[idxA] || !onlineState.myParty[idxB]) return;
            const tmp = onlineState.myParty[idxA];
            onlineState.myParty[idxA] = onlineState.myParty[idxB];
            onlineState.myParty[idxB] = tmp;
            pushOnlineLog(`${onlineState.myParty[idxA].creator.name} と ${onlineState.myParty[idxB].creator.name} を交代！`);
            renderOnlineArena();
        }

        function executeOnlinePlayerSkill(partyIndex, skillIndex) {
            if (!onlineState || !onlineState.isMyTurn) return;
            const unit = onlineState.myParty[partyIndex];
            if (!unit || unit.acted || unit.hp <= 0) return;

            const skill = unit.skills[skillIndex];
            if (!skill) return;

            const mpNeed = skillIndex === 1 ? (skill.consumeAllMp ? 1 : (skill.mpCost || 0)) : 0;
            if (unit.mp < mpNeed) {
                showToast(`MPが足りません（必要MP: ${mpNeed} / 現在MP: ${unit.mp}）`);
                return;
            }
            let spentMp = mpNeed;
            if (skillIndex === 1 && skill.consumeAllMp) {
                spentMp = unit.mp;
                unit.mp = 0;
            } else if (mpNeed > 0) {
                unit.mp = Math.max(0, unit.mp - mpNeed);
            }

            closeSkillPopup();
            unit.acted = true;

            const aliveEnemies = onlineState.enemyParty.filter(e => e && e.hp > 0);
            const target = aliveEnemies[0];
            let dealt = 0;

            if (skill.type === 'buff_party_all_stats_pct') {
                const ratio = skill.ratio || 0.10;
                onlineState.myParty.forEach(ally => {
                    if (ally && ally.hp > 0) {
                        const hpGain = Math.max(1, Math.round(ally.maxHp * ratio));
                        ally.maxHp += hpGain;
                        ally.hp += hpGain;
                        ally.atk = Math.round(ally.atk * (1 + ratio));
                        ally.def = Math.round(ally.def * (1 + ratio));
                        ally.spd = Math.min(60, Math.round(ally.spd * (1 + ratio) + 1));
                    }
                });
                playSfx('levelup');
                pushOnlineLog(`🌌 ${unit.creator.name} の「${skill.name}」（MP-${spentMp}）で味方全員の全ステータス10%アップ！`);
            } else if (skill.type === 'restore_ally_mp') {
                const gain = skill.mpGain || 3;
                const candidates = onlineState.myParty.filter(p => p && p.hp > 0 && p.uid !== unit.uid && p.mp < p.maxMp);
                const targetAlly = candidates[0] || onlineState.myParty.find(p => p && p.hp > 0 && p.uid !== unit.uid) || unit;
                const actualMp = Math.min(targetAlly.maxMp - targetAlly.mp, gain);
                targetAlly.mp += actualMp;
                playSfx('heal');
                pushOnlineLog(`✨ ${unit.creator.name} の「${skill.name}」で ${targetAlly.creator.name} のMP+${actualMp}回復！`);
            } else if (skill.type === 'heal_front_flat') {
                const rec = skill.heal || 30;
                onlineState.myParty.slice(0, 2).forEach(f => {
                    if (f && f.hp > 0) f.hp = Math.min(f.maxHp, f.hp + rec);
                });
                playSfx('heal');
                pushOnlineLog(`🥤 ${unit.creator.name} の「${skill.name}」（MP-${spentMp}）で前衛を${rec}回復！`);
            } else if (skill.type === 'decay_heal_pct') {
                const ratio = Math.max(0, (skill.startRatio || 0.20) - (unit.brainrotUses || 0) * (skill.stepDown || 0.05));
                unit.brainrotUses = (unit.brainrotUses || 0) + 1;
                const rec = Math.round(unit.maxHp * ratio);
                unit.hp = Math.min(unit.maxHp, unit.hp + rec);
                playSfx('heal');
                pushOnlineLog(`🧠 ${unit.creator.name} の「${skill.name}」でHPを${Math.round(ratio * 100)}%（+${rec}）回復！`);
            } else if (skill.type === 'buff_front_all_stats_pct') {
                const ratio = skill.ratio || 0.15;
                onlineState.myParty.slice(0, 2).forEach(f => {
                    if (f && f.hp > 0) {
                        const hpGain = Math.max(1, Math.round(f.maxHp * ratio));
                        f.maxHp += hpGain;
                        f.hp += hpGain;
                        f.atk = Math.round(f.atk * (1 + ratio));
                        f.def = Math.round(f.def * (1 + ratio));
                        f.spd = Math.min(60, Math.round(f.spd * (1 + ratio) + 1));
                    }
                });
                playSfx('levelup');
                pushOnlineLog(`🎪 ${unit.creator.name} の「${skill.name}」で前衛全員の全ステータス15%アップ！`);
            } else if (skill.type === 'fixed_brainwash' && target) {
                const dmg = skill.fixedDamage || 40;
                target.hp = Math.max(0, target.hp - dmg);
                target.brainwashTurns = Math.max(target.brainwashTurns || 0, skill.turns || 3);
                target.brainwashChance = skill.ffChance || 50;
                applyEndureOrReviveUnit(target, pushOnlineLog, onlineState.enemyParty, onlineState.myParty);
                playSfx('skill');
                setTimeout(() => playSfx('hit'), 85);
                pushOnlineLog(`🌀 ${unit.creator.name} の「${skill.name}」（MP-${spentMp}）で ${target.creator.name} に${dmg}ダメージ＆洗脳付与！`);
            } else if (skill.type === 'multi_fixed' && target) {
                const perHit = skill.damagePerHit || 44;
                const hits = skill.hits || 2;
                const totalDmg = perHit * hits;
                target.hp = Math.max(0, target.hp - totalDmg);
                if (unit.fireEnchanted && target.hp > 0) target.burnTurns = 4;
                applyEndureOrReviveUnit(target, pushOnlineLog, onlineState.enemyParty, onlineState.myParty);
                playSfx('skill');
                setTimeout(() => playSfx('hit'), 85);
                pushOnlineLog(`🌊 ${unit.creator.name} の「${skill.name}」で ${target.creator.name} に${perHit}×${hits}ダメージ（合計${totalDmg}）！`);
            } else if (skill.type === 'aoe_multi_fixed') {
                const eachTotal = (skill.damagePerHit || 10) * (skill.hits || 3);
                aliveEnemies.forEach(en => {
                    en.hp = Math.max(0, en.hp - eachTotal);
                    dealt += eachTotal;
                    applyEndureOrReviveUnit(en, pushOnlineLog, onlineState.enemyParty, onlineState.myParty);
                });
                playSfx('skill');
                setTimeout(() => playSfx('hit'), 85);
                pushOnlineLog(`🔫 ${unit.creator.name} の「${skill.name}」で相手全体に合計${dealt}ダメージ！`);
            } else if (skill.type === 'all_bet_doom') {
                const ratio = skill.ratio || 0.80;
                const hpGain = Math.max(1, Math.round(unit.maxHp * ratio));
                unit.maxHp += hpGain;
                unit.hp += hpGain;
                unit.atk = Math.round(unit.atk * (1 + ratio));
                unit.def = Math.round(unit.def * (1 + ratio));
                unit.spd = Math.min(65, Math.round(unit.spd * (1 + ratio) + 2));
                unit.doomCountdown = skill.doomTurns || 5;
                playSfx('levelup');
                pushOnlineLog(`💀 ${unit.creator.name} の「${skill.name}」（MP全消費:${spentMp}）で全ステータス80%アップ！（5ターン後に戦闘不能）`);
            } else if (skill.type === 'random_fixed' && target) {
                const minD = skill.minDamage || 10;
                const maxD = skill.maxDamage || 80;
                const dmg = Math.floor(Math.random() * (maxD - minD + 1)) + minD;
                target.hp = Math.max(0, target.hp - dmg);
                if (unit.fireEnchanted && target.hp > 0) target.burnTurns = 4;
                applyEndureOrReviveUnit(target, pushOnlineLog, onlineState.enemyParty, onlineState.myParty);
                playSfx('skill');
                setTimeout(() => playSfx('hit'), 85);
                pushOnlineLog(`🎲 ${unit.creator.name} の「${skill.name}」で ${target.creator.name} にランダム${dmg}ダメージ！`);
            } else if (skill.type === 'seal_skill' && target) {
                const turns = skill.sealTurns || 2;
                target.skillSealedTurns = Math.max(target.skillSealedTurns || 0, turns);
                playSfx('skill');
                pushOnlineLog(`🚫 ${unit.creator.name} の「${skill.name}」（MP-${mpNeed}）で ${target.creator.name} のスキルを${turns}ターン無効化！`);
            } else if (skill.type === 'fixed_paralyze' && target) {
                const dmg = skill.fixedDamage || 30;
                target.hp = Math.max(0, target.hp - dmg);
                target.paralyzeTurns = Math.max(target.paralyzeTurns || 0, skill.paralyzeTurns || 4);
                if (unit.fireEnchanted && target.hp > 0) target.burnTurns = 4;
                applyEndureOrReviveUnit(target, pushOnlineLog, onlineState.enemyParty, onlineState.myParty);
                playSfx('skill');
                setTimeout(() => playSfx('hit'), 85);
                pushOnlineLog(`⚡ ${unit.creator.name} の「${skill.name}」で ${target.creator.name} に${dmg}ダメージ＆麻痺状態（25%で攻撃不可）にした！`);
            } else if (skill.type === 'weaken_atk_pct' && target) {
                const pct = skill.pct || 0.10;
                const pctLabel = Math.round(pct * 100);
                const down = Math.max(1, Math.round(target.atk * pct));
                target.atk = Math.max(1, target.atk - down);
                playSfx('skill');
                pushOnlineLog(`👢 ${unit.creator.name} の「${skill.name}」（MP-${spentMp}）で ${target.creator.name} の攻撃力−${pctLabel}%（-${down}）！`);
            } else if (skill.type === 'all_bet_boost') {
                const ratio = skill.ratio || 0.80;
                const hpGain = Math.max(1, Math.round(unit.maxHp * ratio));
                unit.maxHp += hpGain;
                unit.hp += hpGain;
                unit.atk = Math.round(unit.atk * (1 + ratio));
                unit.def = Math.round(unit.def * (1 + ratio));
                unit.spd = Math.min(60, Math.round(unit.spd * (1 + ratio) + 2));
                playSfx('levelup');
                pushOnlineLog(`🎰 ${unit.creator.name} の「${skill.name}」（MP全消費:${spentMp}）でステータスが80%上昇！`);
            } else if (skill.type === 'fixed_stun' && target) {
                const dmg = skill.fixedDamage || 30;
                target.hp = Math.max(0, target.hp - dmg);
                target.stunTurns = Math.max(target.stunTurns || 0, skill.stunTurns || 2);
                if (unit.fireEnchanted && target.hp > 0) target.burnTurns = 4;
                applyEndureOrReviveUnit(target, pushOnlineLog, onlineState.enemyParty, onlineState.myParty);
                playSfx('skill');
                setTimeout(() => playSfx('hit'), 85);
                pushOnlineLog(`⛓️ ${unit.creator.name} の「${skill.name}」（MP-${mpNeed}）で ${target.creator.name} に${dmg}ダメージ＆${skill.stunTurns || 2}ターン行動不能！`);
            } else if (skill.type === 'enchant_fire') {
                unit.fireEnchanted = true;
                playSfx('skill');
                pushOnlineLog(`🔥 ${unit.creator.name} が「${skill.name}」を発動！火属性付与状態になった！`);
            } else if (skill.type === 'recoil_attack' && target) {
                const dmg = skill.fixedDamage || 50;
                const rec = skill.recoilDamage || 20;
                target.hp = Math.max(0, target.hp - dmg);
                unit.hp = Math.max(0, unit.hp - rec);
                if (unit.fireEnchanted && target.hp > 0) target.burnTurns = 4;
                applyEndureOrReviveUnit(target, pushOnlineLog, onlineState.enemyParty, onlineState.myParty);
                applyEndureOrReviveUnit(unit, pushOnlineLog, onlineState.myParty, onlineState.enemyParty);
                playSfx('skill');
                setTimeout(() => playSfx('hit'), 85);
                pushOnlineLog(`💥 ${unit.creator.name} の「${skill.name}」で ${target.creator.name} に${dmg}ダメージ（自傷${rec}）！`);
            } else if (skill.type === 'stun_gamble' && target) {
                target.stunTurns = Math.max(target.stunTurns || 0, skill.stunTurns || 2);
                playSfx('skill');
                let msg = `🌀 ${unit.creator.name} の「${skill.name}」で ${target.creator.name} を2ターン行動不能にした！`;
                if (Math.random() * 100 < (skill.selfStunChance || 50)) {
                    unit.stunTurns = 1;
                    msg += ` 自身も金縛りになった！`;
                }
                pushOnlineLog(msg);
            } else if (skill.type === 'fixed_def_down' && target) {
                const dmg = skill.fixedDamage || 35;
                const down = skill.defDown || 1;
                target.hp = Math.max(0, target.hp - dmg);
                target.bonusDef = (target.bonusDef || 0) - down;
                if (unit.fireEnchanted && target.hp > 0) target.burnTurns = 4;
                applyEndureOrReviveUnit(target, pushOnlineLog, onlineState.enemyParty, onlineState.myParty);
                playSfx('skill');
                setTimeout(() => playSfx('hit'), 85);
                pushOnlineLog(`⚔️ ${unit.creator.name} の「${skill.name}」で ${target.creator.name} に${dmg}ダメージ＆防御力−${down}！`);
            } else if (skill.type === 'def_down_only' && target) {
                const down = skill.defDown || 3;
                target.bonusDef = (target.bonusDef || 0) - down;
                playSfx('skill');
                pushOnlineLog(`🙏 ${unit.creator.name} の「${skill.name}」で ${target.creator.name} の防御力を−${down}下げた！`);
            } else if (skill.type === 'debuff_immune') {
                const turns = skill.turns || 8;
                unit.debuffImmuneTurns = Math.max(unit.debuffImmuneTurns || 0, turns);
                unit.stunTurns = 0;
                unit.paralyzeTurns = 0;
                unit.skillSealedTurns = 0;
                playSfx('heal');
                pushOnlineLog(`🛡️ ${unit.creator.name} の「${skill.name}」（MP-${spentMp}）でデバフを${turns}ターン無効化！`);
            } else if (skill.type === 'single_dot_pct' && target) {
                const pct = skill.pct || 0.03;
                const pctLabel = Math.round(pct * 100);
                const dotLabel = skill.label || skill.name;
                target.meltDotTurns = Math.max(target.meltDotTurns || 0, skill.turns || 4);
                target.meltDotPct = pct;
                target.meltDotLabel = dotLabel;
                playSfx('skill');
                pushOnlineLog(`💧 ${unit.creator.name} の「${skill.name}」（MP-${spentMp}）で ${target.creator.name} を毎ターン${pctLabel}%削る！`);
            } else if (skill.type === 'rewind_front_hp') {
                onlineState.myParty.slice(0, 2).forEach(f => {
                    if (f && f.hp > 0) {
                        f.hp = Math.min(f.maxHp, Math.max(1, f.prevTurnHp || f.hp));
                    }
                });
                playSfx('heal');
                pushOnlineLog(`⏪ ${unit.creator.name} の「${skill.name}」（MP-${spentMp}）！前衛のHPが1ターン前の状態に戻った！`);
            } else if (skill.type === 'weaken_all_stats_pct' && target) {
                const pct = skill.pct || 0.10;
                const hpDown = Math.max(1, Math.round(target.maxHp * pct));
                target.maxHp = Math.max(1, target.maxHp - hpDown);
                target.hp = Math.min(target.maxHp, Math.max(1, target.hp - hpDown));
                target.atk = Math.max(1, Math.round(target.atk * (1 - pct)));
                target.def = Math.max(0, Math.round(target.def * (1 - pct)));
                target.spd = Math.max(0, Math.round(target.spd * (1 - pct)));
                playSfx('skill');
                pushOnlineLog(`😛 ${unit.creator.name} の「${skill.name}」（MP-${spentMp}）で ${target.creator.name} の全ステータスを10%ダウン！`);
            } else if (skill.type === 'fixed_attack' && target) {
                const dmg = skill.fixedDamage || 35;
                target.hp = Math.max(0, target.hp - dmg);
                if (unit.fireEnchanted && target.hp > 0) target.burnTurns = 4;
                applyEndureOrReviveUnit(target, pushOnlineLog, onlineState.enemyParty, onlineState.myParty);
                playSfx('skill');
                setTimeout(() => playSfx('hit'), 85);
                pushOnlineLog(`⚔️ ${unit.creator.name} の「${skill.name}」で ${target.creator.name} に${dmg}ダメージ！`);
            } else if (skill.type === 'fixed_acc_down' && target) {
                const dmg = skill.fixedDamage || 80;
                const accDown = skill.accDown || 8;
                target.hp = Math.max(0, target.hp - dmg);
                target.accDown = (target.accDown || 0) + accDown;
                if (unit.fireEnchanted && target.hp > 0) target.burnTurns = 4;
                applyEndureOrReviveUnit(target, pushOnlineLog, onlineState.enemyParty, onlineState.myParty);
                playSfx('skill');
                setTimeout(() => playSfx('hit'), 85);
                pushOnlineLog(`🕶️ ${unit.creator.name} の「${skill.name}」（MP-${spentMp}）で ${target.creator.name} の命中率を${accDown}%下げ、${dmg}ダメージ！`);
            } else if (skill.type === 'drunk_fixed_attack' && target) {
                const dmg = skill.fixedDamage || 30;
                const allies = onlineState.myParty.filter(p => p && p.hp > 0 && p.uid !== unit.uid);
                if (allies.length > 0 && Math.random() * 100 < (skill.friendlyFireChance || 20)) {
                    const ally = allies[Math.floor(Math.random() * allies.length)];
                    ally.hp = Math.max(0, ally.hp - dmg);
                    applyEndureOrReviveUnit(ally, pushOnlineLog, onlineState.myParty, onlineState.enemyParty);
                    playSfx('hit');
                    pushOnlineLog(`🍶 ${unit.creator.name} の「${skill.name}」！泥酔して味方の${ally.creator.name}に${dmg}ダメージ！`);
                } else {
                    target.hp = Math.max(0, target.hp - dmg);
                    if (unit.fireEnchanted && target.hp > 0) target.burnTurns = 4;
                    applyEndureOrReviveUnit(target, pushOnlineLog, onlineState.enemyParty, onlineState.myParty);
                    playSfx('skill');
                    setTimeout(() => playSfx('hit'), 85);
                    pushOnlineLog(`🍶 ${unit.creator.name} の「${skill.name}」で ${target.creator.name} に${dmg}ダメージ！`);
                }
            } else if (skill.type === 'aoe_dot_pct') {
                aliveEnemies.forEach(en => {
                    en.decDotTurns = Math.max(en.decDotTurns || 0, skill.turns || 4);
                    en.decDotPct = skill.pct || 0.03;
                });
                playSfx('skill');
                pushOnlineLog(`🌧️ ${unit.creator.name} の「${skill.name}」（MP-${mpNeed}）！毎ターン相手全体を3%削る！`);
            } else if (skill.type === 'buff_self_def') {
                const gain = skill.defGain || 3;
                unit.bonusDef += gain;
                playSfx('heal');
                pushOnlineLog(`🛡️ ${unit.creator.name} が「${skill.name}」（MP-${mpNeed}）で防御力+${gain}！`);
            } else if (skill.type === 'buff_all_stats_pct') {
                const ratio = skill.ratio || 0.20;
                const pctLabel = Math.round(ratio * 100);
                const hpGain = Math.max(1, Math.round(unit.maxHp * ratio));
                unit.maxHp += hpGain;
                unit.hp += hpGain;
                unit.atk = Math.round(unit.atk * (1 + ratio));
                unit.def = Math.round(unit.def * (1 + ratio));
                unit.spd = Math.min(50, Math.round(unit.spd * (1 + ratio) + 1));
                playSfx('levelup');
                pushOnlineLog(`⚡ ${unit.creator.name} が「${skill.name}」（MP-${mpNeed}）で全ステータス+${pctLabel}%！`);
            } else if (skill.type === 'aoe_fixed') {
                const dmgEach = skill.fixedDamage || 30;
                aliveEnemies.forEach(en => {
                    en.hp = Math.max(0, en.hp - dmgEach);
                    dealt += dmgEach;
                    if (unit.fireEnchanted && en.hp > 0) en.burnTurns = 4;
                    applyEndureOrReviveUnit(en, pushOnlineLog, onlineState.enemyParty, onlineState.myParty);
                });
                playSfx('skill');
                setTimeout(() => playSfx('hit'), 85);
                pushOnlineLog(`💣 ${unit.creator.name} の「${skill.name}」で相手全体に合計${dealt}ダメージ！`);
            } else if (skill.type === 'heal_pct') {
                const rec = Math.max(1, Math.round(unit.maxHp * (skill.healRatio || 0.10)));
                unit.hp = Math.min(unit.maxHp, unit.hp + rec);
                playSfx('heal');
                pushOnlineLog(`💤 ${unit.creator.name} が「${skill.name}」でHPを${Math.round((skill.healRatio || 0.10) * 100)}%（+${rec}）回復！`);
            } else if (skill.type === 'buff_front_def_pct') {
                onlineState.myParty.slice(0, 2).forEach(f => {
                    if (f && f.hp > 0) f.bonusDef += Math.max(1, Math.round((f.def + f.bonusDef) * 0.03));
                });
                playSfx('heal');
                pushOnlineLog(`◾️ ${unit.creator.name} が「${skill.name}」で前衛防御+3%！`);
            } else if (skill.type === 'buff_spd') {
                unit.spd = Math.min(45, unit.spd + skill.value);
                playSfx('heal');
                pushOnlineLog(`${unit.creator.name} が「${skill.name}」を発動！速度+${skill.value}%`);
            } else if (skill.type === 'buff_atk') {
                unit.bonusAtk += skill.value;
                playSfx('skill');
                pushOnlineLog(`${unit.creator.name} が「${skill.name}」を発動！攻撃力+${skill.value}`);
            } else if (skill.type === 'self_heal') {
                const rec = Math.min(unit.maxHp - unit.hp, skill.heal);
                unit.hp += rec;
                playSfx('heal');
                pushOnlineLog(`${unit.creator.name} が「${skill.name}」でHP${rec}回復！`);
            } else if (skill.type === 'heal_def') {
                onlineState.myParty.slice(0, 2).forEach(f => {
                    if (f && f.hp > 0) {
                        f.hp = Math.min(f.maxHp, f.hp + skill.heal);
                        f.bonusDef += (skill.defGain || 0);
                    }
                });
                playSfx('heal');
                pushOnlineLog(`${unit.creator.name} が「${skill.name}」で前衛を回復＆強化！`);
            } else if (skill.type === 'aoe') {
                aliveEnemies.forEach(en => {
                    const effAtk = Math.round((unit.atk + unit.bonusAtk) * (unit.tempAtkMult || 1));
                    const dmg = Math.max(1, Math.round((effAtk + skill.power) - Math.max(0, en.def + (en.bonusDef || 0))));
                    en.hp = Math.max(0, en.hp - dmg);
                    dealt += dmg;
                    applyEndureOrReviveUnit(en, pushOnlineLog, onlineState.enemyParty, onlineState.myParty);
                });
                playSfx('skill');
                setTimeout(() => playSfx('hit'), 85);
                pushOnlineLog(`${unit.creator.name} の「${skill.name}」で相手全体に合計${dealt}ダメージ！`);
            } else if (target) {
                const hits = skill.type === 'multi' ? (skill.hits || 2) : 1;
                const effAtk = Math.round((unit.atk + unit.bonusAtk) * (unit.tempAtkMult || 1));
                for (let i = 0; i < hits; i++) {
                    if (target.hp <= 0) break;
                    const dmg = Math.max(1, Math.round((effAtk + skill.power) - Math.max(0, target.def + (target.bonusDef || 0))));
                    target.hp = Math.max(0, target.hp - dmg);
                    dealt += dmg;
                }
                if (unit.fireEnchanted && target.hp > 0) target.burnTurns = 4;
                applyEndureOrReviveUnit(target, pushOnlineLog, onlineState.enemyParty, onlineState.myParty);
                playSfx('skill');
                setTimeout(() => playSfx('hit'), 85);
                pushOnlineLog(`${unit.creator.name} の「${skill.name}」で ${target.creator.name} に${dealt}ダメージ！`);
            }

            const isOnlineOffensive = ['fixed_attack', 'aoe_fixed', 'multi_fixed', 'aoe_multi_fixed', 'fixed_brainwash', 'random_fixed', 'fixed_paralyze', 'fixed_stun', 'recoil_attack', 'fixed_def_down', 'drunk_fixed_attack', 'aoe', 'attack', 'multi', 'drain', 'pierce', 'weaken_atk'].includes(skill.type);
            if (isOnlineOffensive && (unit.skillSealedTurns || 0) <= 0 && unit.passive && unit.passive.type === 'sin_stack_atk_pct') {
                unit.sinStacks = (unit.sinStacks || 0) + 1;
                const gain = Math.max(1, Math.round(unit.atk * (unit.passive.pct || 0.05)));
                unit.bonusAtk += gain;
                pushOnlineLog(`✝️【${unit.passive.name}】蓄積した罪（${unit.sinStacks}回）により${unit.creator.name}の攻撃力が5%（+${gain}）上がった！`);
            }

            if ((unit.skillSealedTurns || 0) <= 0 && unit.passive && unit.passive.type === 'reeducation_ff') {
                const allies = onlineState.myParty.filter(p => p && p.hp > 0 && p.uid !== unit.uid);
                if (allies.length > 0 && Math.random() * 100 < (unit.passive.chance || 20)) {
                    const ally = allies[Math.floor(Math.random() * allies.length)];
                    const ffDmg = Math.max(1, Math.round((unit.atk + unit.bonusAtk) - (ally.def + ally.bonusDef)));
                    ally.hp = Math.max(0, ally.hp - ffDmg);
                    applyEndureOrReviveUnit(ally, pushOnlineLog, onlineState.myParty, onlineState.enemyParty);
                    playSfx('hit');
                    pushOnlineLog(`💢【${unit.passive.name}】${unit.creator.name}が味方の${ally.creator.name}に${ffDmg}ダメージ！`);
                }
            }

            broadcastOnlineMessage({
                type: 'remote_turn_action',
                action: { partyIndex, skillIndex }
            });

            if (onlineState.enemyParty.every(e => e.hp <= 0)) {
                finishOnlineMatch(true);
                return;
            }
            if (onlineState.myParty.every(u => !u || u.hp <= 0)) {
                finishOnlineMatch(false);
                return;
            }

            const activeFront = onlineState.myParty.slice(0, 2).filter(u => u && u.hp > 0);
            if (activeFront.length > 0 && activeFront.every(u => u.acted)) {
                onlineState.myParty.forEach((u, idx) => {
                    if (!u || u.hp <= 0) return;
                    if ((u.skillSealedTurns || 0) <= 0 && u.passive && u.passive.type === 'villain_hp_swap' && !u.pinchHealedUsed && u.hp <= u.maxHp * 0.5) {
                        const backAllies = onlineState.myParty.slice(2, 4).filter(b => b && b.hp > 0);
                        if (backAllies.length > 0) {
                            u.pinchHealedUsed = true;
                            const targetAlly = backAllies[Math.floor(Math.random() * backAllies.length)];
                            const myOldHp = u.hp;
                            const allyOldHp = targetAlly.hp;
                            u.hp = Math.min(u.maxHp, Math.max(1, allyOldHp));
                            targetAlly.hp = Math.min(targetAlly.maxHp, Math.max(1, myOldHp));
                            playSfx('skill');
                            pushOnlineLog(`🌹【${u.passive.name}】HP半減！${u.creator.name}と後衛の${targetAlly.creator.name}のHPを入れ替えた！`);
                        }
                    }
                    if ((u.skillSealedTurns || 0) <= 0 && u.passive) {
                        if (u.passive.type === 'regen_pct') {
                            const rec = Math.max(1, Math.round(u.maxHp * (u.passive.pct || 0.01)));
                            u.hp = Math.min(u.maxHp, u.hp + rec);
                        } else if (u.passive.type === 'front_regen_pct' && idx < 2) {
                            const pct = u.passive.pct || 0.05;
                            onlineState.myParty.slice(0, 2).forEach(f => {
                                if (f && f.hp > 0) f.hp = Math.min(f.maxHp, f.hp + Math.max(1, Math.round(f.maxHp * pct)));
                            });
                        } else if (u.passive.type === 'front_party_heal_flat' && idx < 2) {
                            onlineState.myParty.forEach(a => {
                                if (a && a.hp > 0) a.hp = Math.min(a.maxHp, a.hp + (u.passive.heal || 3));
                            });
                        } else if (u.passive.type === 'turn_atk_pct') {
                            u.bonusAtk += Math.max(1, Math.round(u.atk * (u.passive.pct || 0.05)));
                        } else if (u.passive.type === 'sleepwalker_trade') {
                            const hpLoss = Math.max(1, Math.round(u.maxHp * (u.passive.hpLossPct || 0.05)));
                            u.hp = Math.max(0, u.hp - hpLoss);
                            u.bonusAtk += Math.max(1, Math.round(u.atk * (u.passive.atkGainPct || 0.05)));
                            applyEndureOrReviveUnit(u, pushOnlineLog, onlineState.myParty, onlineState.enemyParty);
                        } else if (u.passive.type === 'gluttony_regen_slow') {
                            u.hp = Math.min(u.maxHp, u.hp + Math.max(1, Math.round(u.maxHp * (u.passive.healPct || 0.10))));
                            u.spd = Math.max(0, u.spd - (u.passive.spdDown || 1));
                        } else if (u.passive.type === 'turn_all_stats_pct') {
                            const pct = u.passive.pct || 0.01;
                            const hpGain = Math.max(1, Math.round(u.maxHp * pct));
                            u.maxHp += hpGain;
                            u.hp += hpGain;
                            u.atk += Math.max(1, Math.round(u.atk * pct));
                            u.def += Math.max(1, Math.round(u.def * pct));
                            u.spd = Math.min(60, u.spd + 1);
                        } else if (u.passive.type === 'turn_end_atk') {
                            u.bonusAtk += 1;
                        } else if (u.passive.type === 'callboy_drunk') {
                            if (Math.random() * 100 < (u.passive.healChance || 20)) {
                                u.hp = Math.min(u.maxHp, u.hp + (u.passive.heal || 30));
                                u.bonusAtk += (u.passive.atkGain || 1);
                            }
                            const allies = onlineState.myParty.filter(p => p && p.hp > 0 && p.uid !== u.uid);
                            if (allies.length > 0 && Math.random() * 100 < (u.passive.ffChance || 30)) {
                                const ally = allies[Math.floor(Math.random() * allies.length)];
                                ally.hp = Math.max(0, ally.hp - (u.passive.ffDamage || 20));
                                applyEndureOrReviveUnit(ally, pushOnlineLog, onlineState.myParty, onlineState.enemyParty);
                            }
                        } else if (u.passive.type === 'front_mp_regen') {
                            onlineState.myParty.slice(0, 2).forEach(f => {
                                if (f && f.hp > 0) f.mp = Math.min(f.maxMp, f.mp + (u.passive.mpGain || 1));
                            });
                        } else if (u.passive.type === 'front_enemy_hp_drain_pct' && idx < 2) {
                            const pct = u.passive.pct || 0.01;
                            onlineState.enemyParty.forEach(en => {
                                if (en && en.hp > 0) {
                                    en.hp = Math.max(0, en.hp - Math.max(1, Math.round(en.maxHp * pct)));
                                    applyEndureOrReviveUnit(en, pushOnlineLog, onlineState.enemyParty, onlineState.myParty);
                                }
                            });
                        }
                    }
                    if (u.doomerActive && u.hp > 0) {
                        u.hp = Math.max(0, u.hp - Math.max(1, Math.round(u.maxHp * 0.05)));
                        applyEndureOrReviveUnit(u, pushOnlineLog, onlineState.myParty, onlineState.enemyParty);
                    }
                    if (u.doomCountdown > 0 && u.hp > 0) {
                        u.doomCountdown -= 1;
                        if (u.doomCountdown <= 0) {
                            u.hp = 0;
                            u.endureUsed = true;
                            u.revivedUsed = true;
                            pushOnlineLog(`💀 ${u.creator.name} は5ターン経過し力尽きた…！`);
                        }
                    }
                    if (idx >= 2) {
                        u.hp = Math.min(u.maxHp, u.hp + Math.max(1, Math.round(u.maxHp * 0.12)));
                    }
                    u.mp = Math.min(u.maxMp, u.mp + 3);
                });
                onlineState.enemyParty.forEach(en => {
                    if (en && en.hp > 0 && en.burnTurns > 0) {
                        const bd = Math.max(1, Math.round(en.maxHp * 0.01));
                        en.hp = Math.max(0, en.hp - bd);
                        en.burnTurns -= 1;
                        applyEndureOrReviveUnit(en, pushOnlineLog, onlineState.enemyParty, onlineState.myParty);
                        pushOnlineLog(`🔥 火傷で相手 ${en.creator.name} に${bd}ダメージ！`);
                    }
                    if (en && en.hp > 0 && en.decDotTurns > 0) {
                        const dd = Math.max(1, Math.round(en.maxHp * (en.decDotPct || 0.03)));
                        en.hp = Math.max(0, en.hp - dd);
                        en.decDotTurns -= 1;
                        applyEndureOrReviveUnit(en, pushOnlineLog, onlineState.enemyParty, onlineState.myParty);
                        pushOnlineLog(`🌧️ 雨で相手 ${en.creator.name} に${dd}ダメージ！`);
                    }
                    if (en && en.hp > 0 && en.meltDotTurns > 0) {
                        const dotPct = en.meltDotPct || 0.03;
                        const md = Math.max(1, Math.round(en.maxHp * dotPct));
                        en.hp = Math.max(0, en.hp - md);
                        en.meltDotTurns -= 1;
                        applyEndureOrReviveUnit(en, pushOnlineLog, onlineState.enemyParty, onlineState.myParty);
                        pushOnlineLog(`💧 ${en.meltDotLabel || 'メルト'}で相手 ${en.creator.name} に${md}ダメージ！`);
                    }
                });
                if (onlineState.enemyParty.every(e => e.hp <= 0)) {
                    finishOnlineMatch(true);
                    return;
                }
                if (onlineState.myParty.every(u => !u || u.hp <= 0)) {
                    finishOnlineMatch(false);
                    return;
                }
                onlineState.isMyTurn = false;
                renderOnlineArena();

                setTimeout(() => {
                    if (!onlineState || onlineState.status !== 'active' || onlineState.isMyTurn) return;
                    runOpponentTurnAction();
                }, 700);
            } else {
                renderOnlineArena();
            }
        }

        function applyRemoteOpponentAction(action) {
            if (!onlineState || onlineState.status !== 'active' || !action) return;
            const oppUnit = onlineState.enemyParty[action.partyIndex] || onlineState.enemyParty.find(e => e.hp > 0);
            const myTarget = onlineState.myParty.slice(0, 2).find(u => u && u.hp > 0) || onlineState.myParty.find(u => u && u.hp > 0);
            if (!oppUnit || !myTarget) return;

            const sk = oppUnit.skills[action.skillIndex] || oppUnit.skills[0];
            const dmg = Math.max(1, Math.round((oppUnit.atk + (sk ? (sk.power || sk.fixedDamage || 35) : 35)) - (myTarget.def + myTarget.bonusDef)));
            myTarget.hp = Math.max(0, myTarget.hp - dmg);
            playSfx('hit');
            pushOnlineLog(`相手の ${oppUnit.creator.name} が「${sk ? sk.name : '攻撃'}」で ${myTarget.creator.name} に${dmg}ダメージ！`);
            if (myTarget.hp <= 0) {
                applyEndureOrReviveUnit(myTarget, pushOnlineLog, onlineState.myParty, onlineState.enemyParty);
            }

            if (onlineState.myParty.every(u => !u || u.hp <= 0)) {
                finishOnlineMatch(false);
                return;
            }

            onlineState.turn += 1;
            onlineState.isMyTurn = true;
            onlineState.myParty.forEach(u => {
                if (!u) return;
                u.prevTurnHp = u.hp;
                if (u.debuffImmuneTurns > 0) u.debuffImmuneTurns -= 1;
                if (u.tempAtkMultTurns > 0) {
                    u.tempAtkMultTurns -= 1;
                    if (u.tempAtkMultTurns <= 0) u.tempAtkMult = 1;
                }
                if (u.passive && u.passive.type === 'coinflip_all_stats' && (u.skillSealedTurns || 0) <= 0) {
                    const ratio = u.passive.ratio || 0.50;
                    if (Math.random() < 0.5) {
                        const hpGain = Math.max(1, Math.round(u.maxHp * ratio));
                        u.maxHp += hpGain;
                        u.hp += hpGain;
                        u.atk = Math.max(1, Math.round(u.atk * (1 + ratio)));
                        u.def = Math.max(0, Math.round(u.def * (1 + ratio)));
                        u.spd = Math.min(65, Math.max(0, Math.round(u.spd * (1 + ratio) + 1)));
                        pushOnlineLog(`🎲【${u.passive.name}】天国！${u.creator.name}の全ステータスが50%アップ！`);
                    } else {
                        const hpLoss = Math.max(1, Math.round(u.maxHp * ratio));
                        u.maxHp = Math.max(1, u.maxHp - hpLoss);
                        u.hp = Math.min(u.maxHp, Math.max(1, u.hp - hpLoss));
                        u.atk = Math.max(1, Math.round(u.atk * (1 - ratio)));
                        u.def = Math.max(0, Math.round(u.def * (1 - ratio)));
                        u.spd = Math.max(0, Math.round(u.spd * (1 - ratio)));
                        pushOnlineLog(`🎲【${u.passive.name}】地獄！${u.creator.name}の全ステータスが50%ダウン！`);
                    }
                }
                if (u.stunTurns > 0) {
                    u.acted = true;
                    u.stunTurns -= 1;
                } else {
                    u.acted = false;
                }
            });
            renderOnlineArena();
        }

        function runOpponentTurnAction() {
            if (!onlineState || onlineState.status !== 'active') return;
            const aliveOpp = onlineState.enemyParty.filter(e => e.hp > 0);
            const aliveMe = onlineState.myParty.filter(u => u && u.hp > 0);
            if (aliveOpp.length === 0 || aliveMe.length === 0) return;

            aliveOpp.slice(0, 2).forEach(opp => {
                if (opp.stunTurns > 0) {
                    pushOnlineLog(`🌀 相手の ${opp.creator.name} は行動不能！`);
                    opp.stunTurns -= 1;
                    return;
                }
                if (opp.paralyzeTurns > 0) {
                    opp.paralyzeTurns -= 1;
                    if (Math.random() < 0.25) {
                        pushOnlineLog(`⚡ 相手の ${opp.creator.name} は麻痺して攻撃できない！`);
                        return;
                    }
                }
                if (opp.brainwashTurns > 0) {
                    opp.brainwashTurns -= 1;
                    if (Math.random() * 100 < (opp.brainwashChance || 50)) {
                        const others = onlineState.enemyParty.filter(e => e && e.hp > 0 && e.uid !== opp.uid);
                        const allyOpp = others[0] || opp;
                        const bwDmg = Math.max(1, Math.round((opp.atk + 25) - (allyOpp.def + (allyOpp.bonusDef || 0))));
                        allyOpp.hp = Math.max(0, allyOpp.hp - bwDmg);
                        applyEndureOrReviveUnit(allyOpp, pushOnlineLog, onlineState.enemyParty, onlineState.myParty);
                        playSfx('hit');
                        pushOnlineLog(`🌀【メズマライザー洗脳】相手の ${opp.creator.name} が味方の ${allyOpp.creator.name} に${bwDmg}ダメージ！`);
                        return;
                    }
                }
                const frontMe = onlineState.myParty.slice(0, 2).filter(u => u && u.hp > 0);
                const target = frontMe[Math.floor(Math.random() * frontMe.length)] || aliveMe[0];
                if (!target) return;
                const targetPassiveActive = (target.skillSealedTurns || 0) <= 0;
                const effectiveEvade = Math.min(90, target.spd + (opp.accDown || 0));
                if (targetPassiveActive && target.passive && target.passive.type === 'dissociate_nullify' && Math.random() * 100 < (target.passive.chance || 10)) {
                    playSfx('dodge');
                    pushOnlineLog(`🐙【${target.passive.name}】${target.creator.name}が乖離して攻撃を無効化！`);
                } else if (targetPassiveActive && target.passive && target.passive.type === 'clone_evade' && Math.random() * 100 < (target.passive.chance || 30)) {
                    playSfx('dodge');
                    pushOnlineLog(`🚃【${target.passive.name}】${target.creator.name}は分身しており攻撃が当たらなかった！`);
                } else if (Math.random() * 100 < effectiveEvade) {
                    playSfx('dodge');
                    pushOnlineLog(`${target.creator.name} が ${opp.creator.name} の攻撃を回避！（回避率 ${effectiveEvade}%）`);
                } else {
                    const dmg = Math.max(1, Math.round((opp.atk + 28) - (target.def + target.bonusDef)));
                    target.hp = Math.max(0, target.hp - dmg);
                    playSfx('hit');
                    pushOnlineLog(`相手の ${opp.creator.name} の攻撃！${target.creator.name} に${dmg}ダメージ`);
                    if (targetPassiveActive && target.passive && target.passive.type === 'counter_double' && Math.random() * 100 < (target.passive.chance || 20)) {
                        const counterDmg = dmg * 2;
                        opp.hp = Math.max(0, opp.hp - counterDmg);
                        applyEndureOrReviveUnit(opp, pushOnlineLog, onlineState.enemyParty, onlineState.myParty);
                        playSfx('skill');
                        pushOnlineLog(`⚡【${target.passive.name}】${target.creator.name}が相手に倍の${counterDmg}ダメージを返した！`);
                    }
                    if (target.hp <= 0) {
                        applyEndureOrReviveUnit(target, pushOnlineLog, onlineState.myParty, onlineState.enemyParty);
                    } else if ((target.skillSealedTurns || 0) <= 0 && target.passive && target.passive.type === 'villain_hp_swap' && !target.pinchHealedUsed && target.hp <= target.maxHp * 0.5) {
                        const backAllies = onlineState.myParty.slice(2, 4).filter(b => b && b.hp > 0);
                        if (backAllies.length > 0) {
                            target.pinchHealedUsed = true;
                            const targetAlly = backAllies[Math.floor(Math.random() * backAllies.length)];
                            const myOldHp = target.hp;
                            const allyOldHp = targetAlly.hp;
                            target.hp = Math.min(target.maxHp, Math.max(1, allyOldHp));
                            targetAlly.hp = Math.min(targetAlly.maxHp, Math.max(1, myOldHp));
                            playSfx('skill');
                            pushOnlineLog(`🌹【${target.passive.name}】HP半減！${target.creator.name}と後衛の${targetAlly.creator.name}のHPを入れ替えた！`);
                        }
                    }
                }
            });

            if (onlineState.enemyParty.every(e => !e || e.hp <= 0)) {
                finishOnlineMatch(true);
                return;
            }
            if (onlineState.myParty.every(u => !u || u.hp <= 0)) {
                finishOnlineMatch(false);
                return;
            }

            onlineState.turn += 1;
            onlineState.isMyTurn = true;
            onlineState.myParty.forEach(u => {
                if (!u) return;
                u.prevTurnHp = u.hp;
                if (u.debuffImmuneTurns > 0) u.debuffImmuneTurns -= 1;
                if (u.tempAtkMultTurns > 0) {
                    u.tempAtkMultTurns -= 1;
                    if (u.tempAtkMultTurns <= 0) u.tempAtkMult = 1;
                }
                if (u.passive && u.passive.type === 'coinflip_all_stats' && (u.skillSealedTurns || 0) <= 0) {
                    const ratio = u.passive.ratio || 0.50;
                    if (Math.random() < 0.5) {
                        const hpGain = Math.max(1, Math.round(u.maxHp * ratio));
                        u.maxHp += hpGain;
                        u.hp += hpGain;
                        u.atk = Math.max(1, Math.round(u.atk * (1 + ratio)));
                        u.def = Math.max(0, Math.round(u.def * (1 + ratio)));
                        u.spd = Math.min(65, Math.max(0, Math.round(u.spd * (1 + ratio) + 1)));
                        pushOnlineLog(`🎲【${u.passive.name}】天国！${u.creator.name}の全ステータスが50%アップ！`);
                    } else {
                        const hpLoss = Math.max(1, Math.round(u.maxHp * ratio));
                        u.maxHp = Math.max(1, u.maxHp - hpLoss);
                        u.hp = Math.min(u.maxHp, Math.max(1, u.hp - hpLoss));
                        u.atk = Math.max(1, Math.round(u.atk * (1 - ratio)));
                        u.def = Math.max(0, Math.round(u.def * (1 - ratio)));
                        u.spd = Math.max(0, Math.round(u.spd * (1 - ratio)));
                        pushOnlineLog(`🎲【${u.passive.name}】地獄！${u.creator.name}の全ステータスが50%ダウン！`);
                    }
                }
                if (u.stunTurns > 0) {
                    if (u.debuffImmuneTurns > 0) {
                        u.stunTurns = 0;
                        u.acted = false;
                    } else {
                        u.acted = true;
                        u.stunTurns -= 1;
                    }
                } else if (u.paralyzeTurns > 0) {
                    if (u.debuffImmuneTurns > 0) {
                        u.paralyzeTurns = 0;
                        u.acted = false;
                    } else {
                        u.paralyzeTurns -= 1;
                        if (Math.random() < 0.25) {
                            u.acted = true;
                            pushOnlineLog(`⚡ ${u.creator.name} は麻痺して攻撃できない！`);
                        } else {
                            u.acted = false;
                        }
                    }
                } else {
                    u.acted = false;
                }
            });
            renderOnlineArena();
        }

        function finishOnlineMatch(won) {
            if (!onlineState) return;
            onlineState.status = 'finished';
            let reward = won ? 200 : 40;
            let jackpot = false;
            if (won) {
                const hasIyowa = onlineState.myParty.some(u => u && u.hp > 0 && u.passive && u.passive.type === 'jackpot_coin' && (u.skillSealedTurns || 0) <= 0);
                if (hasIyowa && Math.floor(Math.random() * 7) === 0) {
                    reward *= 5;
                    jackpot = true;
                }
            }
            coins += reward;
            saveCollection();
            if (won) {
                playSfx('victory');
                pushOnlineLog(jackpot ? `🎰 ジャックポット発動！コイン5倍で+${reward}コイン獲得！` : `🏆 対戦勝利！+${reward}コインを獲得しました！`);
                showToast(jackpot ? `🎰 ジャックポット！+${reward}コイン獲得！` : `合言葉対戦に勝利！+${reward}コイン獲得！`);
            } else {
                playSfx('defeat');
                pushOnlineLog(`対戦敗北… 参加賞+${reward}コインを獲得しました。`);
                showToast(`対戦終了… 参加賞+${reward}コイン獲得`);
            }
            renderOnlineArena();
            setTimeout(() => {
                detachRoomListeners();
                onlineState = null;
                renderOnlineLobby();
            }, 1500);
        }

        function renderOnlineArena() {
            if (!onlineState) return;
            document.getElementById('online-room-badge').textContent = `合言葉: ${onlineState.passcode}`;
            document.getElementById('online-turn-badge').textContent = `TURN ${onlineState.turn}`;
            document.getElementById('opponent-name-label').textContent = onlineState.opponentName;
            document.getElementById('online-phase-badge').textContent = onlineState.isMyTurn ? 'あなたのターン' : '相手のターン';

            const renderEnemySlot = (u) => {
                if (!u) return `<div class="bg-slate-950/50 border border-dashed border-slate-800 rounded-2xl p-2 text-center text-xs text-slate-600">空き</div>`;
                const pct = Math.max(0, Math.round((u.hp / u.maxHp) * 100));
                const dead = u.hp <= 0;
                return `
                    <div class="bg-slate-950/80 border ${dead ? 'border-slate-800 opacity-40' : 'border-rose-500/40'} rounded-2xl p-2 flex items-center gap-2.5">
                        ${generateCreatorIllustration(u.creator, "w-10 h-10")}
                        <div class="min-w-0 flex-grow">
                            <div class="flex justify-between text-xs font-black">
                                <span class="text-white truncate">${u.creator.name}</span>
                                <span class="text-rose-300 shrink-0 ml-1">${u.hp}/${u.maxHp}</span>
                            </div>
                            <div class="w-full h-1.5 bg-slate-900 rounded-full overflow-hidden mt-1">
                                <div class="h-full bg-gradient-to-r from-rose-500 to-amber-400" style="width:${pct}%"></div>
                            </div>
                        </div>
                    </div>
                `;
            };

            document.getElementById('online-enemy-front-grid').innerHTML =
                renderEnemySlot(onlineState.enemyParty[0]) + renderEnemySlot(onlineState.enemyParty[1]);
            document.getElementById('online-enemy-back-grid').innerHTML =
                renderEnemySlot(onlineState.enemyParty[2]) + renderEnemySlot(onlineState.enemyParty[3]);

            const renderMySlot = (u, idx) => {
                if (!u) return `<div class="bg-slate-950/40 border border-dashed border-slate-800 rounded-2xl p-3 text-center text-xs text-slate-600">空き枠</div>`;
                const pct = Math.max(0, Math.round((u.hp / u.maxHp) * 100));
                const mpPct = Math.max(0, Math.round((u.mp / u.maxMp) * 100));
                const dead = u.hp <= 0;
                const badges = [
                    u.fireEnchanted ? '🔥火付与' : '',
                    u.doomerActive ? '🌃幻覚2倍' : '',
                    u.sinStacks > 0 ? `✝️罪×${u.sinStacks}` : '',
                    u.doomCountdown > 0 ? `💀あと${u.doomCountdown}T` : '',
                    u.paralyzeTurns > 0 ? '⚡麻痺' : '',
                    u.stunTurns > 0 ? '🌀金縛り' : '',
                    u.skillSealedTurns > 0 ? '🚫スキル無効' : '',
                    u.debuffImmuneTurns > 0 ? `🛡️デバフ無効(${u.debuffImmuneTurns})` : '',
                    (u.tempAtkMult || 1) > 1 ? '🔥ATK1.5倍' : ''
                ].filter(Boolean).join(' ');

                return `
                    <div onclick="${dead ? '' : `openOnlineSkillPopup(${idx})`}" class="bg-slate-950/80 border ${dead ? 'border-slate-800 opacity-40' : (u.acted || !onlineState.isMyTurn ? 'border-slate-700' : 'border-miku/50 hover:border-miku cursor-pointer')} rounded-2xl p-2.5 flex items-center gap-3 transition">
                        ${generateCreatorIllustration(u.creator, "w-12 h-12")}
                        <div class="min-w-0 flex-grow">
                            <div class="flex items-center justify-between gap-1">
                                <span class="text-xs sm:text-sm font-black text-white truncate">${u.creator.name} ${badges ? `<span class="text-[10px] text-amber-300">${badges}</span>` : ''}</span>
                                <span class="text-[10px] font-black px-2 py-0.5 rounded-full ${dead ? 'bg-slate-800 text-slate-500' : (u.acted ? 'bg-slate-800 text-slate-400' : 'bg-miku/20 text-miku')}">
                                    ${dead ? '不能' : (u.acted ? '済' : '技選択')}
                                </span>
                            </div>
                            <div class="flex items-center justify-between text-[11px] font-bold mt-1">
                                <span class="text-emerald-300">HP ${u.hp}/${u.maxHp}</span>
                                <span class="text-indigo-300">MP ${u.mp}/${u.maxMp}</span>
                                <span class="text-slate-400">Lv.${u.level}</span>
                            </div>
                            <div class="w-full h-1.5 bg-slate-900 rounded-full overflow-hidden mt-1">
                                <div class="h-full bg-gradient-to-r from-emerald-400 to-miku transition-all duration-300" style="width:${pct}%"></div>
                            </div>
                            <div class="w-full h-1 bg-slate-900 rounded-full overflow-hidden mt-1">
                                <div class="h-full bg-gradient-to-r from-indigo-400 to-sky-400 transition-all duration-300" style="width:${mpPct}%"></div>
                            </div>
                        </div>
                    </div>
                `;
            };

            document.getElementById('online-my-front-grid').innerHTML =
                renderMySlot(onlineState.myParty[0], 0) + renderMySlot(onlineState.myParty[1], 1);
            document.getElementById('online-my-back-grid').innerHTML =
                renderMySlot(onlineState.myParty[2], 2) + renderMySlot(onlineState.myParty[3], 3);

            document.getElementById('online-battle-log-box').innerHTML =
                onlineState.logs.map(l => `<p class="leading-snug border-b border-slate-900 pb-0.5">${l}</p>`).join('');
        }
    </script>
</body>
</html>
