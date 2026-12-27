```html
<!DOCTYPE html>
<html lang="pt-BR">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>QR Coin — Banco Digital</title>
  <script src="https://cdn.tailwindcss.com"></script>
  <link rel="preconnect" href="https://fonts.googleapis.com" />
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
  <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700;800&display=swap" rel="stylesheet" />
  <style>
    /* Estética institucional de banco digital (navy, slate e esmeralda) */
    *, *::before, *::after { box-sizing: border-box; }

    body {
      margin: 0;
      min-height: 100vh;
      font-family: 'Inter', system-ui, -apple-system, BlinkMacSystemFont, sans-serif;
      color: #0f172a;
      background:
        radial-gradient(circle at 12% 0%, rgba(15, 118, 110, 0.14), transparent 44%),
        radial-gradient(circle at 90% 8%, rgba(15, 23, 42, 0.14), transparent 46%),
        #eef2f6;
      overflow-x: hidden;
    }

    .bank-hero {
      background: linear-gradient(135deg, #091526 0%, #102640 58%, #0c4a42 100%);
      color: #f8fafc;
      box-shadow: 0 22px 48px -20px rgba(9, 21, 38, 0.58);
    }

    .bank-panel {
      background: #ffffff;
      border: 1px solid #e2e8f0;
      box-shadow: 0 10px 28px -16px rgba(15, 23, 42, 0.12);
    }

    .qr-canvas {
      image-rendering: pixelated;
      border-radius: 14px;
    }
  </style>
</head>
<body class="antialiased">
  <div class="min-h-screen flex flex-col">
    <!-- Cabeçalho institucional -->
    <header class="bg-white/95 backdrop-blur border-b border-slate-200 sticky top-0 z-30">
      <div class="max-w-5xl mx-auto px-4 sm:px-6 h-16 flex items-center justify-between gap-3">
        <div class="flex items-center gap-3 min-w-0">
          <div class="h-9 w-9 rounded-xl bg-slate-950 text-emerald-400 flex items-center justify-center font-extrabold text-sm tracking-tight shrink-0">
            QC
          </div>
          <div class="min-w-0">
            <div class="text-base font-extrabold tracking-tight text-slate-900 leading-none">QR Coin</div>
            <div class="text-[11px] text-slate-500 mt-0.5 truncate">Banco Digital</div>
          </div>
        </div>

        <div class="flex items-center gap-2 shrink-0">
          <span id="netPill" class="inline-flex items-center gap-1.5 px-2.5 py-1 rounded-full text-[11px] font-semibold bg-slate-100 text-slate-700 border border-slate-200">
            <span id="netDot" class="h-2 w-2 rounded-full bg-emerald-500"></span>
            <span id="netText">Offline</span>
          </span>
          <button id="headerLockBtn" type="button" class="hidden px-3 py-1.5 rounded-xl text-xs font-semibold text-slate-700 bg-slate-100 hover:bg-slate-200 transition cursor-pointer">
            Bloquear
          </button>
        </div>
      </div>
    </header>

    <!-- Avisos discretos -->
    <div class="max-w-5xl w-full mx-auto px-4 sm:px-6 pt-4">
      <div id="alertBanner" class="hidden rounded-2xl px-4 py-3 text-sm font-medium border" role="status"></div>
    </div>

    <main class="flex-1 max-w-5xl w-full mx-auto px-4 sm:px-6 py-5 sm:py-7 flex flex-col gap-6">
      <!-- TELA INICIAL: ENTRAR / CADASTRAR / REDEFINIR SENHA -->
      <section id="authSection" class="max-w-md w-full mx-auto my-auto bank-panel rounded-3xl p-6 sm:p-8 flex flex-col gap-5">
        <div class="flex items-center gap-1.5 bg-slate-100 p-1 rounded-2xl" role="tablist">
          <button id="tabLogin" type="button" role="tab" aria-selected="true" class="flex-1 py-2.5 rounded-xl text-xs sm:text-sm font-bold bg-white text-slate-900 shadow-sm transition cursor-pointer">
            Entrar
          </button>
          <button id="tabRegister" type="button" role="tab" aria-selected="false" class="flex-1 py-2.5 rounded-xl text-xs sm:text-sm font-bold text-slate-600 hover:text-slate-900 transition cursor-pointer">
            Criar conta
          </button>
        </div>

        <!-- Desbloquear / Entrar -->
        <form id="loginForm" class="flex flex-col gap-4">
          <div>
            <h1 class="text-xl font-extrabold text-slate-900">Acesse sua conta</h1>
            <p id="loginHint" class="text-xs sm:text-sm text-slate-500 mt-1">
              Digite sua senha para desbloquear o aplicativo.
            </p>
          </div>

          <div id="profileCard" class="hidden rounded-2xl bg-slate-50 border border-slate-200 px-4 py-3">
            <div class="text-[11px] uppercase tracking-wider font-semibold text-slate-400">Titular</div>
            <div id="profileName" class="text-sm font-bold text-slate-900"></div>
            <div id="profileEmail" class="text-xs text-slate-500"></div>
          </div>

          <div class="flex flex-col gap-1.5">
            <label for="loginPass" class="text-xs font-semibold text-slate-700">Senha</label>
            <input id="loginPass" type="password" required autocomplete="current-password" placeholder="Digite sua senha" class="w-full rounded-xl border border-slate-300 px-3.5 py-2.5 text-sm text-slate-900 focus:outline-none focus:ring-2 focus:ring-teal-600" />
          </div>

          <button type="submit" class="w-full py-3 rounded-2xl bg-slate-950 hover:bg-slate-800 text-white font-bold text-sm transition cursor-pointer">
            Desbloquear conta
          </button>

          <div class="flex items-center justify-between pt-1">
            <button id="showResetBtn" type="button" class="text-xs font-semibold text-teal-700 hover:text-teal-800 underline underline-offset-4 cursor-pointer">
              Redefinir senha
            </button>
            <button id="showRegisterLink" type="button" class="text-xs font-semibold text-slate-500 hover:text-slate-900 cursor-pointer">
              Nova conta
            </button>
          </div>
        </form>

        <!-- Cadastro local simples -->
        <form id="registerForm" class="hidden flex-col gap-4">
          <div>
            <h1 class="text-xl font-extrabold text-slate-900">Abra sua conta QR Coin</h1>
            <p class="text-xs sm:text-sm text-slate-500 mt-1">
              Sem confirmação de e-mail. Sua privacidade fica protegida neste aparelho.
            </p>
          </div>

          <div class="flex flex-col gap-1.5">
            <label for="regName" class="text-xs font-semibold text-slate-700">Nome completo</label>
            <input id="regName" type="text" required placeholder="Ex.: Ana Souza" class="w-full rounded-xl border border-slate-300 px-3.5 py-2.5 text-sm text-slate-900 focus:outline-none focus:ring-2 focus:ring-teal-600" />
          </div>

          <div class="flex flex-col gap-1.5">
            <label for="regEmail" class="text-xs font-semibold text-slate-700">E-mail</label>
            <input id="regEmail" type="email" required placeholder="ana@exemplo.com" class="w-full rounded-xl border border-slate-300 px-3.5 py-2.5 text-sm text-slate-900 focus:outline-none focus:ring-2 focus:ring-teal-600" />
          </div>

          <div class="flex flex-col gap-1.5">
            <label for="regPass" class="text-xs font-semibold text-slate-700">Criar senha</label>
            <input id="regPass" type="password" required minlength="4" placeholder="Mínimo de 4 caracteres" class="w-full rounded-xl border border-slate-300 px-3.5 py-2.5 text-sm text-slate-900 focus:outline-none focus:ring-2 focus:ring-teal-600" />
          </div>

          <button type="submit" class="w-full py-3 rounded-2xl bg-teal-700 hover:bg-teal-600 text-white font-bold text-sm transition cursor-pointer">
            Criar conta
          </button>
        </form>

        <!-- Redefinir senha -->
        <form id="resetForm" class="hidden flex-col gap-4">
          <div>
            <h2 class="text-lg font-extrabold text-slate-900">Redefinir senha</h2>
            <p class="text-xs text-slate-500 mt-1">
              Informe o nome e o e-mail cadastrados para cadastrar uma nova senha.
            </p>
          </div>

          <div class="flex flex-col gap-1.5">
            <label for="resetName" class="text-xs font-semibold text-slate-700">Nome completo</label>
            <input id="resetName" type="text" required class="w-full rounded-xl border border-slate-300 px-3.5 py-2.5 text-sm text-slate-900 focus:outline-none focus:ring-2 focus:ring-teal-600" />
          </div>

          <div class="flex flex-col gap-1.5">
            <label for="resetEmail" class="text-xs font-semibold text-slate-700">E-mail</label>
            <input id="resetEmail" type="email" required class="w-full rounded-xl border border-slate-300 px-3.5 py-2.5 text-sm text-slate-900 focus:outline-none focus:ring-2 focus:ring-teal-600" />
          </div>

          <div class="flex flex-col gap-1.5">
            <label for="resetPass" class="text-xs font-semibold text-slate-700">Nova senha</label>
            <input id="resetPass" type="password" required minlength="4" placeholder="Mínimo de 4 caracteres" class="w-full rounded-xl border border-slate-300 px-3.5 py-2.5 text-sm text-slate-900 focus:outline-none focus:ring-2 focus:ring-teal-600" />
          </div>

          <div class="flex gap-2">
            <button type="button" id="cancelResetBtn" class="flex-1 py-2.5 rounded-xl border border-slate-300 text-slate-700 font-semibold text-xs sm:text-sm hover:bg-slate-50 cursor-pointer">
              Voltar
            </button>
            <button type="submit" class="flex-1 py-2.5 rounded-xl bg-slate-950 hover:bg-slate-800 text-white font-bold text-xs sm:text-sm cursor-pointer">
              Salvar senha
            </button>
          </div>
        </form>
      </section>

      <!-- TELA PRINCIPAL: CONTA, SALDO, COBRAR, PAGAR E EXTRATO -->
      <section id="bankSection" class="hidden flex-col gap-6">
        <!-- Cartão de conta e saldo -->
        <div class="bank-hero rounded-3xl p-6 sm:p-7 flex flex-col gap-6">
          <div class="flex flex-wrap items-start justify-between gap-4">
            <div>
              <div class="text-xs uppercase tracking-widest text-emerald-300 font-semibold">Olá, <span id="greetingName">Cliente</span></div>
              <div class="flex items-center gap-2 mt-1">
                <span id="accountNumberText" class="text-sm font-medium text-slate-200 tabular-nums">Ag. 0001 • Cc ••••••-0</span>
                <button id="toggleAccountBtn" type="button" class="text-[11px] font-semibold text-emerald-300 hover:text-emerald-200 underline underline-offset-4 cursor-pointer">
                  Mostrar conta
                </button>
              </div>
            </div>

            <button id="toggleBalanceBtn" type="button" class="px-3.5 py-2 rounded-xl bg-white/10 hover:bg-white/15 text-xs font-semibold text-white transition cursor-pointer">
              Ocultar saldo
            </button>
          </div>

          <div class="flex flex-col md:flex-row md:items-end justify-between gap-5">
            <div>
              <div class="text-xs text-slate-300">Saldo disponível</div>
              <div id="balanceText" class="text-3xl sm:text-4xl font-extrabold tracking-tight text-white tabular-nums mt-1">
                R$ 1.500,00
              </div>
            </div>

            <nav class="grid grid-cols-2 sm:grid-cols-4 gap-2 w-full md:w-auto" aria-label="Menu da conta">
              <button type="button" data-view="home" class="nav-btn px-4 py-3 rounded-2xl bg-white text-slate-950 font-bold text-xs sm:text-sm transition cursor-pointer">
                Saldo / Início
              </button>
              <button type="button" data-view="charge" class="nav-btn px-4 py-3 rounded-2xl bg-emerald-400 hover:bg-emerald-300 text-slate-950 font-bold text-xs sm:text-sm transition cursor-pointer">
                Cobrar
              </button>
              <button type="button" data-view="pay" class="nav-btn px-4 py-3 rounded-2xl bg-white/12 hover:bg-white/20 text-white font-bold text-xs sm:text-sm transition cursor-pointer">
                Pagar
              </button>
              <button type="button" data-view="statement" class="nav-btn px-4 py-3 rounded-2xl bg-white/12 hover:bg-white/20 text-white font-semibold text-xs sm:text-sm transition cursor-pointer">
                Extrato
              </button>
            </nav>
          </div>
        </div>

        <!-- VISÃO: SALDO / INÍCIO -->
        <div id="view-home" class="bank-view grid grid-cols-1 md:grid-cols-3 gap-4">
          <button type="button" data-view="charge" class="bank-panel rounded-3xl p-5 text-left hover:border-teal-500/50 transition cursor-pointer flex flex-col gap-1.5">
            <span class="text-xs font-bold uppercase tracking-wider text-teal-700">Receber</span>
            <span class="text-lg font-extrabold text-slate-900">Gerar QR de cobrança</span>
            <span class="text-xs text-slate-500">Apresente o QR Code para receber na hora.</span>
          </button>

          <button type="button" data-view="pay" class="bank-panel rounded-3xl p-5 text-left hover:border-slate-400 transition cursor-pointer flex flex-col gap-1.5">
            <span class="text-xs font-bold uppercase tracking-wider text-slate-600">Transferir / Pagar</span>
            <span class="text-lg font-extrabold text-slate-900">Ler QR Code</span>
            <span class="text-xs text-slate-500">Escaneie a cobrança e confirme com sua senha.</span>
          </button>

          <button type="button" data-view="statement" class="bank-panel rounded-3xl p-5 text-left hover:border-slate-400 transition cursor-pointer flex flex-col gap-1.5">
            <span class="text-xs font-bold uppercase tracking-wider text-slate-600">Histórico</span>
            <span class="text-lg font-extrabold text-slate-900">Ver extrato completo</span>
            <span id="homeTxSummary" class="text-xs text-slate-500">Acompanhe entradas e saídas.</span>
          </button>
        </div>

        <!-- VISÃO: COBRAR -->
        <div id="view-charge" class="bank-view hidden grid-cols-1 lg:grid-cols-12 gap-5 items-start">
          <div class="lg:col-span-7 bank-panel rounded-3xl p-5 sm:p-6 flex flex-col gap-5">
            <div>
              <h2 class="text-lg font-bold text-slate-900">Cobrar com QR Code</h2>
              <p class="text-xs text-slate-500">Defina o valor e mostre o QR Code para quem vai pagar.</p>
            </div>

            <div class="flex flex-wrap gap-2">
              <button type="button" data-amt="15" class="amt-chip px-3.5 py-2 rounded-xl text-xs font-bold bg-slate-100 hover:bg-slate-200 text-slate-800 cursor-pointer">R$ 15</button>
              <button type="button" data-amt="25" class="amt-chip px-3.5 py-2 rounded-xl text-xs font-bold bg-slate-100 hover:bg-slate-200 text-slate-800 cursor-pointer">R$ 25</button>
              <button type="button" data-amt="50" class="amt-chip px-3.5 py-2 rounded-xl text-xs font-bold bg-slate-100 hover:bg-slate-200 text-slate-800 cursor-pointer">R$ 50</button>
              <button type="button" data-amt="100" class="amt-chip px-3.5 py-2 rounded-xl text-xs font-bold bg-slate-100 hover:bg-slate-200 text-slate-800 cursor-pointer">R$ 100</button>
              <button type="button" data-amt="250" class="amt-chip px-3.5 py-2 rounded-xl text-xs font-bold bg-slate-100 hover:bg-slate-200 text-slate-800 cursor-pointer">R$ 250</button>
            </div>

            <div class="grid grid-cols-1 sm:grid-cols-2 gap-3">
              <div class="flex flex-col gap-1.5">
                <label for="chargeAmtInput" class="text-xs font-semibold text-slate-700">Valor (R$)</label>
                <input id="chargeAmtInput" type="number" min="1" max="1000000" step="1" value="50" class="rounded-xl border border-slate-300 px-3.5 py-2.5 text-base font-bold text-slate-900 tabular-nums focus:outline-none focus:ring-2 focus:ring-teal-600" />
              </div>
              <div class="flex flex-col gap-1.5">
                <label for="chargeMemoInput" class="text-xs font-semibold text-slate-700">Identificação (opcional)</label>
                <input id="chargeMemoInput" type="text" placeholder="Ex.: Padaria, mercado..." class="rounded-xl border border-slate-300 px-3.5 py-2.5 text-sm text-slate-900 focus:outline-none focus:ring-2 focus:ring-teal-600" />
              </div>
            </div>

            <div class="flex flex-wrap gap-2.5">
              <button id="makeChargeBtn" type="button" class="flex-1 py-3 px-5 rounded-2xl bg-teal-700 hover:bg-teal-600 text-white font-bold text-sm transition cursor-pointer">
                Gerar QR Code
              </button>
              <button id="newChargeBtn" type="button" class="py-3 px-4 rounded-2xl border border-slate-300 text-slate-700 hover:bg-slate-50 font-semibold text-sm transition cursor-pointer">
                Nova cobrança
              </button>
            </div>
          </div>

          <div class="lg:col-span-5 bank-panel rounded-3xl p-6 flex flex-col items-center gap-4 text-center">
            <span class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-emerald-50 text-emerald-700 text-xs font-semibold">
              <span class="h-2 w-2 rounded-full bg-emerald-500"></span>
              QR Code pronto para leitura
            </span>
            <div id="chargeDisplayAmt" class="text-2xl font-extrabold text-slate-900 tabular-nums">R$ 50,00</div>
            <div class="bg-white p-4 rounded-2xl border border-slate-200">
              <canvas id="chargeCanvas" width="228" height="228" class="qr-canvas"></canvas>
            </div>
            <p class="text-xs text-slate-500 max-w-xs">
              Código criptografado para leitura exclusiva do QR Coin.
            </p>
          </div>
        </div>

        <!-- VISÃO: PAGAR -->
        <div id="view-pay" class="bank-view hidden grid-cols-1 lg:grid-cols-12 gap-5 items-start">
          <div class="lg:col-span-6 bank-panel rounded-3xl p-5 sm:p-6 flex flex-col gap-4">
            <div>
              <h2 class="text-lg font-bold text-slate-900">Pagar com QR Code</h2>
              <p class="text-xs text-slate-500">Aponte a câmera para o QR Code da cobrança.</p>
            </div>

            <div class="relative rounded-2xl overflow-hidden bg-slate-950 aspect-video flex items-center justify-center">
              <video id="scannerVideo" playsinline muted class="w-full h-full object-cover hidden"></video>
              <div id="scannerIdle" class="p-6 text-center flex flex-col items-center gap-3">
                <div class="text-sm font-semibold text-slate-200">Câmera desligada</div>
                <button id="openScannerBtn" type="button" class="px-4 py-2.5 rounded-xl bg-emerald-400 hover:bg-emerald-300 text-slate-950 font-bold text-xs cursor-pointer">
                  Abrir câmera
                </button>
              </div>
            </div>

            <div class="flex flex-wrap items-center justify-between gap-2">
              <button id="closeScannerBtn" type="button" class="hidden px-3.5 py-2 rounded-xl border border-slate-300 text-slate-700 text-xs font-semibold cursor-pointer">
                Fechar câmera
              </button>
              <button id="toggleFallbackBtn" type="button" class="text-xs font-semibold text-slate-500 hover:text-slate-900 underline underline-offset-4 cursor-pointer">
                Colar código / Simular leitura
              </button>
            </div>

            <div id="fallbackBox" class="hidden rounded-2xl bg-slate-50 border border-slate-200 p-4 flex flex-col gap-2.5">
              <label for="pasteCodeInput" class="text-xs font-semibold text-slate-700">Código da cobrança</label>
              <textarea id="pasteCodeInput" rows="2" placeholder="QRCOIN:ENC1:..." class="w-full rounded-xl border border-slate-300 bg-white p-2.5 text-xs text-slate-800 focus:outline-none focus:ring-2 focus:ring-teal-600"></textarea>
              <div class="flex flex-wrap justify-end gap-2">
                <button id="simulateCurrentBtn" type="button" class="px-3 py-1.5 rounded-xl border border-slate-300 bg-white text-slate-700 text-xs font-semibold cursor-pointer">
                  Simular cobrança atual
                </button>
                <button id="readCodeBtn" type="button" class="px-3.5 py-1.5 rounded-xl bg-slate-950 text-white text-xs font-semibold cursor-pointer">
                  Ler código
                </button>
              </div>
            </div>
          </div>

          <div class="lg:col-span-6 bank-panel rounded-3xl p-5 sm:p-6 flex flex-col gap-4">
            <h3 class="text-base font-bold text-slate-900">Confirmar pagamento</h3>

            <div class="rounded-2xl bg-slate-50 border border-slate-200 p-4 flex flex-col gap-1">
              <div class="text-xs text-slate-500">Valor a pagar</div>
              <div id="payAmtPreview" class="text-2xl font-extrabold text-slate-900 tabular-nums">R$ 0,00</div>
              <div id="payRecipientPreview" class="text-sm font-semibold text-slate-700">Aguardando QR Code</div>
              <div id="payStatusPreview" class="text-xs text-slate-500"></div>
            </div>

            <div class="flex flex-col gap-1.5">
              <label for="payPassInput" class="text-xs font-semibold text-slate-700">Senha para autorizar</label>
              <input id="payPassInput" type="password" autocomplete="current-password" placeholder="Digite sua senha" class="w-full rounded-xl border border-slate-300 px-3.5 py-2.5 text-sm text-slate-900 focus:outline-none focus:ring-2 focus:ring-teal-600" />
            </div>

            <button id="authorizePayBtn" type="button" disabled class="w-full py-3.5 rounded-2xl bg-slate-950 disabled:opacity-40 disabled:cursor-not-allowed hover:bg-slate-800 text-white font-bold text-sm transition cursor-pointer">
              Confirmar pagamento
            </button>

            <div id="receiptBanner" class="hidden rounded-2xl bg-emerald-50 border border-emerald-200 p-4 flex flex-col gap-2">
              <div class="flex items-center justify-between">
                <span class="text-xs font-bold uppercase tracking-wider text-emerald-800">Comprovante de pagamento</span>
                <span id="receiptVal" class="text-base font-extrabold text-emerald-950 tabular-nums"></span>
              </div>
              <div id="receiptWho" class="text-xs text-emerald-900"></div>
              <div class="flex items-center justify-between pt-1">
                <span id="receiptTimer" class="text-[11px] text-emerald-700">Voltando ao início...</span>
                <button id="receiptNowBtn" type="button" class="px-3 py-1.5 rounded-xl bg-emerald-700 text-white text-xs font-bold cursor-pointer">
                  Ver saldo
                </button>
              </div>
            </div>
          </div>
        </div>

        <!-- VISÃO: EXTRATO & BACKUP -->
        <div id="view-statement" class="bank-view hidden bank-panel rounded-3xl p-5 sm:p-6 flex flex-col gap-5">
          <div class="flex flex-wrap items-center justify-between gap-3">
            <div>
              <h2 class="text-lg font-bold text-slate-900">Extrato</h2>
              <p class="text-xs text-slate-500">Movimentações registradas nesta conta.</p>
            </div>

            <div class="flex flex-wrap gap-2">
              <button id="exportJsonBtn" type="button" class="px-3.5 py-2 rounded-xl bg-slate-950 hover:bg-slate-800 text-white text-xs font-bold cursor-pointer">
                Exportar JSON
              </button>
              <label class="px-3.5 py-2 rounded-xl border border-slate-300 hover:bg-slate-50 text-slate-800 text-xs font-bold cursor-pointer">
                Importar / Mesclar JSON
                <input id="importJsonInput" type="file" accept="application/json" class="hidden" />
              </label>
            </div>
          </div>

          <div id="statementRows" class="flex flex-col divide-y divide-slate-100"></div>
        </div>
      </section>
    </main>
  </div>

  <script>
    (function () {
      'use strict';

      const STORAGE_KEY = 'qrcoin_bank_v1';
      const QR_PREFIX = 'QRCOIN:ENC1:';
      const INITIAL_BALANCE = 1500;
      const KEY_MATERIAL = 'QRCOIN_BANK_AES_KEY_V1';

      let state = loadState();
      let unlocked = false;
      let activeView = 'home';
      let hideBalance = false;
      let revealAccount = false;
      let lastChargeQr = '';
      let pendingCharge = null;
      let streamRef = null;
      let scanRaf = null;
      let submitting = false;
      let returnInterval = null;

      function defaultState() {
        return {
          account: null,
          balance: INITIAL_BALANCE,
          transactions: [],
          paidNonces: {}
        };
      }

      function normalizeNonces(raw) {
        const out = {};
        if (!raw || typeof raw !== 'object') return out;
        Object.keys(raw).forEach((k) => {
          const v = raw[k];
          if (v && typeof v === 'object') {
            out[k] = { amount: Number(v.amount || 0), merchant: String(v.merchant || 'Cobrança'), at: v.at || new Date().toISOString() };
          } else {
            out[k] = { amount: 0, merchant: 'Cobrança', at: new Date().toISOString() };
          }
        });
        return out;
      }

      function loadState() {
        try {
          const raw = localStorage.getItem(STORAGE_KEY);
          if (!raw) return defaultState();
          const p = JSON.parse(raw);
          return {
            account: p.account && typeof p.account === 'object' ? p.account : null,
            balance: typeof p.balance === 'number' ? p.balance : INITIAL_BALANCE,
            transactions: Array.isArray(p.transactions) ? p.transactions : [],
            paidNonces: normalizeNonces(p.paidNonces)
          };
        } catch (_) {
          return defaultState();
        }
      }

      function saveState() {
        try {
          localStorage.setItem(STORAGE_KEY, JSON.stringify(state));
        } catch (_) {
          notify('Não foi possível salvar os dados neste aparelho.', 'err');
        }
      }

      function fmtBRL(v) {
        return Number(v || 0).toLocaleString('pt-BR', { style: 'currency', currency: 'BRL' });
      }

      function esc(s) {
        return String(s || '')
          .replace(/&/g, '&amp;')
          .replace(/</g, '&lt;')
          .replace(/>/g, '&gt;')
          .replace(/"/g, '&quot;');
      }

      function notify(msg, tone) {
        const el = document.getElementById('alertBanner');
        el.classList.remove('hidden');
        el.className = 'rounded-2xl px-4 py-3 text-sm font-medium border ';
        if (tone === 'err') el.className += 'bg-rose-50 border-rose-200 text-rose-800';
        else if (tone === 'warn') el.className += 'bg-amber-50 border-amber-200 text-amber-800';
        else el.className += 'bg-emerald-50 border-emerald-200 text-emerald-800';
        el.textContent = msg;
      }

      function updateNetStatus() {
        const online = navigator.onLine;
        document.getElementById('netDot').className = online ? 'h-2 w-2 rounded-full bg-teal-600' : 'h-2 w-2 rounded-full bg-emerald-500';
        document.getElementById('netText').textContent = online ? 'Online' : 'Offline';
      }

      function randomBytes(n) {
        const arr = new Uint8Array(n);
        if (window.crypto && window.crypto.getRandomValues) {
          window.crypto.getRandomValues(arr);
        } else {
          for (let i = 0; i < n; i++) arr[i] = Math.floor(Math.random() * 256);
        }
        return arr;
      }

      function toHex(bytes) {
        return Array.from(bytes, b => b.toString(16).padStart(2, '0')).join('');
      }

      function toB64Url(bytes) {
        let bin = '';
        for (let i = 0; i < bytes.length; i++) bin += String.fromCharCode(bytes[i]);
        return btoa(bin).replace(/\+/g, '-').replace(/\//g, '_').replace(/=+$/, '');
      }

      function fromB64Url(s) {
        const norm = s.replace(/-/g, '+').replace(/_/g, '/');
        const pad = norm.length % 4 === 0 ? '' : '='.repeat(4 - (norm.length % 4));
        const bin = atob(norm + pad);
        const out = new Uint8Array(bin.length);
        for (let i = 0; i < bin.length; i++) out[i] = bin.charCodeAt(i);
        return out;
      }

      async function sha256Salted(salt, password) {
        const data = new TextEncoder().encode(`${salt}:${password}`);
        if (window.crypto && window.crypto.subtle) {
          const digest = await window.crypto.subtle.digest('SHA-256', data);
          return toHex(new Uint8Array(digest));
        }
        let h1 = 0x811c9dc5;
        let h2 = 0x01000193;
        for (let i = 0; i < data.length; i++) {
          h1 = Math.imul(h1 ^ data[i], 0x01000193) >>> 0;
          h2 ^= (data[i] + i * 29);
        }
        return (h1.toString(16).padStart(8, '0') + h2.toString(16).padStart(8, '0')).repeat(4);
      }

      async function getAesKey() {
        const raw = new TextEncoder().encode(KEY_MATERIAL);
        const hash = await window.crypto.subtle.digest('SHA-256', raw);
        return window.crypto.subtle.importKey('raw', hash, { name: 'AES-GCM' }, false, ['encrypt', 'decrypt']);
      }

      function fallbackStream(iv, len) {
        const out = new Uint8Array(len);
        let seed = 0x811c9dc5;
        for (let i = 0; i < iv.length; i++) seed = Math.imul(seed ^ iv[i], 0x01000193) >>> 0;
        for (let i = 0; i < len; i++) {
          seed = (Math.imul(seed, 1664525) + 1013904223) >>> 0;
          out[i] = (seed >>> ((i % 4) * 8)) & 0xff;
        }
        return out;
      }

      async function encryptEnvelope(payloadObj) {
        const plain = new TextEncoder().encode(JSON.stringify(payloadObj));
        const iv = randomBytes(12);
        if (window.crypto && window.crypto.subtle) {
          const key = await getAesKey();
          const cipherBuf = await window.crypto.subtle.encrypt({ name: 'AES-GCM', iv }, key, plain);
          const cipherBytes = new Uint8Array(cipherBuf);
          const packed = new Uint8Array(1 + iv.length + cipherBytes.length);
          packed[0] = 1; // versão AES-GCM
          packed.set(iv, 1);
          packed.set(cipherBytes, 1 + iv.length);
          return QR_PREFIX + toB64Url(packed);
        }
        const ks = fallbackStream(iv, plain.length);
        const enc = new Uint8Array(plain.length);
        for (let i = 0; i < plain.length; i++) enc[i] = plain[i] ^ ks[i];
        const packed = new Uint8Array(1 + iv.length + enc.length);
        packed[0] = 2; // fallback
        packed.set(iv, 1);
        packed.set(enc, 1 + iv.length);
        return QR_PREFIX + toB64Url(packed);
      }

      async function decryptEnvelope(rawText) {
        const clean = String(rawText || '').trim().replace(/\s+/g, '');
        if (!clean.startsWith(QR_PREFIX)) {
          return { ok: false, error: 'QR Code não pertence ao QR Coin.' };
        }
        try {
          const packed = fromB64Url(clean.slice(QR_PREFIX.length));
          if (packed.length < 15) return { ok: false, error: 'QR Code incompleto.' };
          const mode = packed[0];
          const iv = packed.slice(1, 13);
          const body = packed.slice(13);

          let plainBytes;
          if (mode === 1 && window.crypto && window.crypto.subtle) {
            const key = await getAesKey();
            const decBuf = await window.crypto.subtle.decrypt({ name: 'AES-GCM', iv }, key, body);
            plainBytes = new Uint8Array(decBuf);
          } else if (mode === 2) {
            const ks = fallbackStream(iv, body.length);
            plainBytes = new Uint8Array(body.length);
            for (let i = 0; i < body.length; i++) plainBytes[i] = body[i] ^ ks[i];
          } else {
            return { ok: false, error: 'Formato de QR Code não suportado.' };
          }

          const obj = JSON.parse(new TextDecoder().decode(plainBytes));
          if (!obj || typeof obj.nonce !== 'string' || typeof obj.amount !== 'number' || obj.amount <= 0) {
            return { ok: false, error: 'Dados da cobrança inválidos.' };
          }
          return {
            ok: true,
            nonce: obj.nonce,
            amount: Math.floor(obj.amount),
            recipient: typeof obj.recipient === 'string' && obj.recipient.trim() ? obj.recipient.trim() : 'Conta QR Coin',
            memo: typeof obj.memo === 'string' ? obj.memo.trim() : ''
          };
        } catch (_) {
          return { ok: false, error: 'QR Code inválido ou adulterado.' };
        }
      }

      function drawQr(canvas, text) {
        const ctx = canvas.getContext('2d');
        const modules = 25;
        const cell = Math.floor(canvas.width / modules);
        const offset = Math.floor((canvas.width - cell * modules) / 2);

        ctx.fillStyle = '#ffffff';
        ctx.fillRect(0, 0, canvas.width, canvas.height);

        let seed = 0x811c9dc5;
        for (let i = 0; i < text.length; i++) {
          seed = Math.imul(seed ^ text.charCodeAt(i), 0x01000193) >>> 0;
        }

        const isFinder = (r, c) =>
          (r < 7 && c < 7) || (r < 7 && c >= modules - 7) || (r >= modules - 7 && c < 7);

        const paintFinder = (r0, c0) => {
          for (let r = 0; r < 7; r++) {
            for (let c = 0; c < 7; c++) {
              const border = r === 0 || r === 6 || c === 0 || c === 6;
              const dot = r >= 2 && r <= 4 && c >= 2 && c <= 4;
              ctx.fillStyle = (border || dot) ? '#091526' : '#ffffff';
              ctx.fillRect(offset + (c0 + c) * cell, offset + (r0 + r) * cell, cell, cell);
            }
          }
        };

        paintFinder(0, 0);
        paintFinder(0, modules - 7);
        paintFinder(modules - 7, 0);

        for (let r = 0; r < modules; r++) {
          for (let c = 0; c < modules; c++) {
            if (isFinder(r, c)) continue;
            seed ^= (r * 131 + c * 977 + text.length * 43) >>> 0;
            seed = (Math.imul(seed, 1664525) + 1013904223) >>> 0;
            if (((seed >>> 24) & 1) === 1) {
              ctx.fillStyle = '#091526';
              ctx.fillRect(offset + c * cell, offset + r * cell, cell, cell);
            }
          }
        }
      }

      function setAuthTab(tab) {
        document.getElementById('loginForm').classList.toggle('hidden', tab !== 'login');
        document.getElementById('registerForm').classList.toggle('hidden', tab !== 'register');
        document.getElementById('resetForm').classList.toggle('hidden', tab !== 'reset');

        const isLogin = tab === 'login';
        document.getElementById('tabLogin').setAttribute('aria-selected', isLogin ? 'true' : 'false');
        document.getElementById('tabRegister').setAttribute('aria-selected', tab === 'register' ? 'true' : 'false');
        document.getElementById('tabLogin').className = isLogin
          ? 'flex-1 py-2.5 rounded-xl text-xs sm:text-sm font-bold bg-white text-slate-900 shadow-sm transition cursor-pointer'
          : 'flex-1 py-2.5 rounded-xl text-xs sm:text-sm font-bold text-slate-600 hover:text-slate-900 transition cursor-pointer';
        document.getElementById('tabRegister').className = tab === 'register'
          ? 'flex-1 py-2.5 rounded-xl text-xs sm:text-sm font-bold bg-white text-slate-900 shadow-sm transition cursor-pointer'
          : 'flex-1 py-2.5 rounded-xl text-xs sm:text-sm font-bold text-slate-600 hover:text-slate-900 transition cursor-pointer';
      }

      function renderAuth() {
        document.getElementById('authSection').classList.remove('hidden');
        document.getElementById('bankSection').classList.add('hidden');
        document.getElementById('headerLockBtn').classList.add('hidden');

        const card = document.getElementById('profileCard');
        if (state.account) {
          card.classList.remove('hidden');
          document.getElementById('profileName').textContent = state.account.name;
          document.getElementById('profileEmail').textContent = state.account.email;
          document.getElementById('loginHint').textContent = 'Digite sua senha para desbloquear sua conta.';
          setAuthTab('login');
        } else {
          card.classList.add('hidden');
          document.getElementById('loginHint').textContent = 'Crie sua conta local para começar.';
          setAuthTab('register');
        }
      }

      function renderAccountHeader() {
        const acc = state.account || { name: 'Cliente', email: '', accountNo: '004812-9' };
        const firstName = acc.name.trim().split(/\s+/)[0] || 'Cliente';
        document.getElementById('greetingName').textContent = firstName;
        document.getElementById('accountNumberText').textContent = revealAccount
          ? `Ag. 0001 • Cc ${acc.accountNo || '004812-9'}`
          : 'Ag. 0001 • Cc ••••••-0';
        document.getElementById('toggleAccountBtn').textContent = revealAccount ? 'Ocultar conta' : 'Mostrar conta';
        document.getElementById('balanceText').textContent = hideBalance ? 'R$ •••••' : fmtBRL(state.balance);
        document.getElementById('toggleBalanceBtn').textContent = hideBalance ? 'Mostrar saldo' : 'Ocultar saldo';
        document.getElementById('homeTxSummary').textContent = `${state.transactions.length} lançamento${state.transactions.length === 1 ? '' : 's'} na conta.`;
      }

      function renderStatement() {
        const container = document.getElementById('statementRows');
        if (!state.transactions.length) {
          container.innerHTML = '<div class="py-10 text-center text-sm text-slate-400">Nenhuma movimentação registrada.</div>';
          return;
        }
        container.innerHTML = state.transactions.map((tx) => {
          const isOut = tx.direction === 'out';
          const when = new Date(tx.timestamp).toLocaleString('pt-BR', { dateStyle: 'short', timeStyle: 'short' });
          return `
            <div class="py-3.5 flex items-center justify-between gap-3">
              <div class="min-w-0">
                <div class="text-sm font-semibold text-slate-900 truncate">${esc(tx.title)}</div>
                <div class="text-xs text-slate-500 truncate">${esc(tx.detail || 'Concluído')} • ${when}</div>
              </div>
              <div class="text-sm font-extrabold tabular-nums shrink-0 ${isOut ? 'text-slate-900' : 'text-emerald-700'}">
                ${isOut ? '-' : '+'}${fmtBRL(tx.amount)}
              </div>
            </div>
          `;
        }).join('');
      }

      function switchView(view) {
        activeView = view;
        document.querySelectorAll('.bank-view').forEach((el) => {
          const match = el.id === `view-${view}`;
          el.classList.toggle('hidden', !match);
          if (view === 'home' || view === 'charge' || view === 'pay') {
            el.classList.toggle('grid', match);
          }
        });
        document.querySelectorAll('.nav-btn').forEach((btn) => {
          const active = btn.getAttribute('data-view') === view;
          btn.className = active
            ? 'nav-btn px-4 py-3 rounded-2xl bg-white text-slate-950 font-bold text-xs sm:text-sm transition cursor-pointer'
            : 'nav-btn px-4 py-3 rounded-2xl bg-white/12 hover:bg-white/20 text-white font-semibold text-xs sm:text-sm transition cursor-pointer';
        });
        if (view !== 'pay') stopScanner();
        if (view === 'charge' && !lastChargeQr) generateCharge();
        if (view === 'statement') renderStatement();
      }

      async function generateCharge() {
        const amt = Math.floor(Number(document.getElementById('chargeAmtInput').value || 0));
        if (amt <= 0) {
          notify('Informe um valor válido para cobrar.', 'err');
          return;
        }
        const memo = document.getElementById('chargeMemoInput').value.trim();
        const recipient = state.account ? state.account.name : 'Conta QR Coin';
        const nonce = toHex(randomBytes(8));
        const qr = await encryptEnvelope({ nonce, amount: amt, recipient, memo, ts: Date.now() });
        lastChargeQr = qr;
        document.getElementById('chargeDisplayAmt').textContent = fmtBRL(amt);
        drawQr(document.getElementById('chargeCanvas'), qr);
      }

      async function inspectPaymentCode(rawText) {
        const res = await decryptEnvelope(rawText);
        const amtEl = document.getElementById('payAmtPreview');
        const whoEl = document.getElementById('payRecipientPreview');
        const stEl = document.getElementById('payStatusPreview');
        const btn = document.getElementById('authorizePayBtn');

        if (!res.ok) {
          pendingCharge = null;
          btn.disabled = true;
          amtEl.textContent = fmtBRL(0);
          whoEl.textContent = 'Aguardando QR Code';
          stEl.textContent = res.error;
          return;
        }

        amtEl.textContent = fmtBRL(res.amount);
        whoEl.textContent = res.recipient + (res.memo ? ` • ${res.memo}` : '');

        if (state.paidNonces[res.nonce]) {
          pendingCharge = null;
          btn.disabled = true;
          stEl.textContent = 'Esta cobrança já foi paga.';
          return;
        }
        if (state.balance < res.amount) {
          pendingCharge = null;
          btn.disabled = true;
          stEl.textContent = 'Saldo insuficiente.';
          return;
        }

        pendingCharge = res;
        stEl.textContent = 'Pronto para confirmar.';
        btn.disabled = submitting;
      }

      async function startScanner() {
        const video = document.getElementById('scannerVideo');
        const idle = document.getElementById('scannerIdle');
        const openBtn = document.getElementById('openScannerBtn');
        const closeBtn = document.getElementById('closeScannerBtn');

        if (!navigator.mediaDevices || !navigator.mediaDevices.getUserMedia) {
          notify('Câmera indisponível neste dispositivo. Use "Colar código / Simular leitura".', 'warn');
          return;
        }

        try {
          streamRef = await navigator.mediaDevices.getUserMedia({
            video: { facingMode: { ideal: 'environment' } },
            audio: false
          });
          video.srcObject = streamRef;
          await video.play();
          video.classList.remove('hidden');
          idle.classList.add('hidden');
          openBtn.classList.add('hidden');
          closeBtn.classList.remove('hidden');

          const detector = typeof window.BarcodeDetector === 'function'
            ? new window.BarcodeDetector({ formats: ['qr_code'] })
            : null;

          const loop = async () => {
            if (!streamRef) return;
            try {
              if (detector && video.readyState >= 2) {
                const hits = await detector.detect(video);
                if (hits && hits.length && hits[0].rawValue) {
                  const val = String(hits[0].rawValue).trim();
                  if (val.startsWith(QR_PREFIX)) {
                    document.getElementById('pasteCodeInput').value = val;
                    await inspectPaymentCode(val);
                    stopScanner();
                    notify('QR Code lido. Confirme com sua senha.', 'ok');
                    return;
                  }
                }
              }
            } catch (_) {
              // Quadro em análise
            }
            scanRaf = requestAnimationFrame(loop);
          };
          scanRaf = requestAnimationFrame(loop);
        } catch (_) {
          notify('Não foi possível acessar a câmera.', 'warn');
        }
      }

      function stopScanner() {
        if (scanRaf) { cancelAnimationFrame(scanRaf); scanRaf = null; }
        if (streamRef) { streamRef.getTracks().forEach(t => t.stop()); streamRef = null; }
        const video = document.getElementById('scannerVideo');
        video.pause();
        video.srcObject = null;
        video.classList.add('hidden');
        document.getElementById('scannerIdle').classList.remove('hidden');
        document.getElementById('openScannerBtn').classList.remove('hidden');
        document.getElementById('closeScannerBtn').classList.add('hidden');
      }

      // Auth listeners
      document.getElementById('tabLogin').addEventListener('click', () => setAuthTab('login'));
      document.getElementById('tabRegister').addEventListener('click', () => setAuthTab('register'));
      document.getElementById('showRegisterLink').addEventListener('click', () => setAuthTab('register'));
      document.getElementById('showResetBtn').addEventListener('click', () => setAuthTab('reset'));
      document.getElementById('cancelResetBtn').addEventListener('click', () => setAuthTab('login'));

      document.getElementById('registerForm').addEventListener('submit', async (e) => {
        e.preventDefault();
        const name = document.getElementById('regName').value.trim();
        const email = document.getElementById('regEmail').value.trim().toLowerCase();
        const pass = document.getElementById('regPass').value;
        if (name.length < 2 || pass.length < 4) {
          notify('Informe nome e senha com pelo menos 4 caracteres.', 'err');
          return;
        }
        const salt = toHex(randomBytes(16));
        const hash = await sha256Salted(salt, pass);
        const accountNo = String(Math.floor(100000 + Math.random() * 899999)) + '-' + Math.floor(Math.random() * 9);
        state = {
          account: { name, email, salt, hash, accountNo },
          balance: INITIAL_BALANCE,
          transactions: [
            {
              id: 'init-' + Date.now(),
              direction: 'in',
              title: 'Saldo inicial',
              detail: 'Conta QR Coin',
              amount: INITIAL_BALANCE,
              timestamp: new Date().toISOString()
            }
          ],
          paidNonces: {}
        };
        saveState();
        unlocked = true;
        document.getElementById('registerForm').reset();
        document.getElementById('bankSection').classList.remove('hidden');
        document.getElementById('authSection').classList.add('hidden');
        document.getElementById('headerLockBtn').classList.remove('hidden');
        renderAccountHeader();
        renderStatement();
        switchView('home');
        notify('Conta criada com sucesso.', 'ok');
      });

      document.getElementById('loginForm').addEventListener('submit', async (e) => {
        e.preventDefault();
        if (!state.account) { setAuthTab('register'); return; }
        const pass = document.getElementById('loginPass').value;
        const hash = await sha256Salted(state.account.salt, pass);
        if (hash !== state.account.hash) {
          notify('Senha incorreta.', 'err');
          return;
        }
        document.getElementById('loginPass').value = '';
        unlocked = true;
        document.getElementById('bankSection').classList.remove('hidden');
        document.getElementById('authSection').classList.add('hidden');
        document.getElementById('headerLockBtn').classList.remove('hidden');
        renderAccountHeader();
        renderStatement();
        switchView('home');
        notify('Conta desbloqueada.', 'ok');
      });

      document.getElementById('resetForm').addEventListener('submit', async (e) => {
        e.preventDefault();
        if (!state.account) { notify('Nenhuma conta cadastrada.', 'err'); return; }
        const name = document.getElementById('resetName').value.trim().toLowerCase();
        const email = document.getElementById('resetEmail').value.trim().toLowerCase();
        const newPass = document.getElementById('resetPass').value;
        if (name !== state.account.name.trim().toLowerCase() || email !== state.account.email.trim().toLowerCase()) {
          notify('Nome ou e-mail não conferem com a conta.', 'err');
          return;
        }
        const salt = toHex(randomBytes(16));
        const hash = await sha256Salted(salt, newPass);
        state.account.salt = salt;
        state.account.hash = hash;
        saveState();
        document.getElementById('resetForm').reset();
        setAuthTab('login');
        notify('Senha redefinida com sucesso.', 'ok');
      });

      // Bank listeners
      document.getElementById('headerLockBtn').addEventListener('click', () => {
        unlocked = false;
        stopScanner();
        renderAuth();
      });

      document.getElementById('toggleBalanceBtn').addEventListener('click', () => {
        hideBalance = !hideBalance;
        renderAccountHeader();
      });

      document.getElementById('toggleAccountBtn').addEventListener('click', () => {
        revealAccount = !revealAccount;
        renderAccountHeader();
      });

      document.querySelectorAll('[data-view]').forEach((el) => {
        el.addEventListener('click', () => switchView(el.getAttribute('data-view')));
      });

      document.querySelectorAll('.amt-chip').forEach((btn) => {
        btn.addEventListener('click', () => {
          document.getElementById('chargeAmtInput').value = btn.getAttribute('data-amt');
          generateCharge();
        });
      });

      document.getElementById('makeChargeBtn').addEventListener('click', generateCharge);
      document.getElementById('newChargeBtn').addEventListener('click', generateCharge);

      document.getElementById('openScannerBtn').addEventListener('click', startScanner);
      document.getElementById('closeScannerBtn').addEventListener('click', stopScanner);

      document.getElementById('toggleFallbackBtn').addEventListener('click', () => {
        document.getElementById('fallbackBox').classList.toggle('hidden');
      });

      document.getElementById('simulateCurrentBtn').addEventListener('click', async () => {
        if (!lastChargeQr) await generateCharge();
        document.getElementById('pasteCodeInput').value = lastChargeQr;
        await inspectPaymentCode(lastChargeQr);
      });

      document.getElementById('readCodeBtn').addEventListener('click', async () => {
        await inspectPaymentCode(document.getElementById('pasteCodeInput').value);
      });

      document.getElementById('authorizePayBtn').addEventListener('click', async () => {
        if (submitting || !pendingCharge || !state.account) return;
        const pass = document.getElementById('payPassInput').value;
        if (!pass) { notify('Digite sua senha para confirmar.', 'err'); return; }
        const hash = await sha256Salted(state.account.salt, pass);
        if (hash !== state.account.hash) { notify('Senha incorreta.', 'err'); return; }

        submitting = true;
        document.getElementById('authorizePayBtn').disabled = true;

        try {
          if (state.paidNonces[pendingCharge.nonce]) {
            notify('Esta cobrança já foi paga.', 'err');
            return;
          }
          if (state.balance < pendingCharge.amount) {
            notify('Saldo insuficiente.', 'err');
            return;
          }

          const now = new Date().toISOString();
          state.balance -= pendingCharge.amount;
          state.paidNonces[pendingCharge.nonce] = {
            amount: pendingCharge.amount,
            merchant: pendingCharge.recipient,
            at: now
          };
          state.transactions.unshift({
            id: 'tx-' + Date.now(),
            direction: 'out',
            title: `Pagamento — ${pendingCharge.recipient}`,
            detail: pendingCharge.memo || 'QR Code',
            amount: pendingCharge.amount,
            timestamp: now
          });
          saveState();

          document.getElementById('payPassInput').value = '';
          document.getElementById('pasteCodeInput').value = '';
          renderAccountHeader();
          renderStatement();

          const banner = document.getElementById('receiptBanner');
          banner.classList.remove('hidden');
          document.getElementById('receiptVal').textContent = fmtBRL(pendingCharge.amount);
          document.getElementById('receiptWho').textContent = `Pago para ${pendingCharge.recipient}`;

          pendingCharge = null;
          await inspectPaymentCode('');

          let sec = 4;
          document.getElementById('receiptTimer').textContent = `Voltando ao início em ${sec}s...`;
          if (returnInterval) clearInterval(returnInterval);
          returnInterval = setInterval(() => {
            sec -= 1;
            if (sec <= 0) {
              clearInterval(returnInterval);
              returnInterval = null;
              banner.classList.add('hidden');
              switchView('home');
            } else {
              document.getElementById('receiptTimer').textContent = `Voltando ao início em ${sec}s...`;
            }
          }, 1000);

          notify('Pagamento concluído.', 'ok');
        } finally {
          submitting = false;
        }
      });

      document.getElementById('receiptNowBtn').addEventListener('click', () => {
        if (returnInterval) { clearInterval(returnInterval); returnInterval = null; }
        document.getElementById('receiptBanner').classList.add('hidden');
        switchView('home');
      });

      document.getElementById('exportJsonBtn').addEventListener('click', () => {
        const blob = new Blob([JSON.stringify(state, null, 2)], { type: 'application/json' });
        const url = URL.createObjectURL(blob);
        const a = document.createElement('a');
        a.href = url;
        a.download = `qrcoin-backup-${new Date().toISOString().slice(0, 10)}.json`;
        a.click();
        setTimeout(() => URL.revokeObjectURL(url), 1000);
        notify('Backup JSON exportado.', 'ok');
      });

      document.getElementById('importJsonInput').addEventListener('change', (e) => {
        const file = e.target.files && e.target.files[0];
        if (!file) return;
        const reader = new FileReader();
        reader.onload = () => {
          try {
            const imp = JSON.parse(String(reader.result || '{}'));
            if (typeof imp.balance !== 'number' || !Array.isArray(imp.transactions)) {
              notify('Arquivo JSON inválido.', 'err');
              return;
            }
            const mergedNonces = { ...normalizeNonces(state.paidNonces), ...normalizeNonces(imp.paidNonces) };
            const map = new Map();
            [...imp.transactions, ...state.transactions].forEach((tx, idx) => {
              if (!tx || typeof tx !== 'object') return;
              const k = tx.id || `${tx.timestamp || ''}-${idx}`;
              if (!map.has(k)) map.set(k, tx);
            });
            state = {
              account: imp.account && typeof imp.account === 'object' ? imp.account : state.account,
              balance: imp.balance,
              transactions: Array.from(map.values()).sort((a, b) => String(b.timestamp || '').localeCompare(String(a.timestamp || ''))),
              paidNonces: mergedNonces
            };
            saveState();
            renderAccountHeader();
            renderStatement();
            notify('Backup mesclado com sucesso.', 'ok');
          } catch (_) {
            notify('Falha ao importar JSON.', 'err');
          }
        };
        reader.readAsText(file);
        e.target.value = '';
      });

      window.addEventListener('online', updateNetStatus);
      window.addEventListener('offline', updateNetStatus);

      updateNetStatus();
      if (unlocked && state.account) {
        document.getElementById('bankSection').classList.remove('hidden');
        document.getElementById('authSection').classList.add('hidden');
        document.getElementById('headerLockBtn').classList.remove('hidden');
        renderAccountHeader();
        renderStatement();
        switchView('home');
      } else {
        renderAuth();
      }
    })();
  </script>
</body>
</html>
```
